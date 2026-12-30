# unitpost/laravel

Laravel wrapper around [`unitpost/unitpost`](https://packagist.org/packages/unitpost/unitpost).

```bash
composer require unitpost/laravel
```

```php
use Unitpost\Laravel\Facades\Unitpost;

$result = Unitpost::email()->send([
    'from' => 'Acme <team@acme.com>',
    'to' => 'user@example.com',
    'subject' => 'Hello',
    'html' => '<p>Hi</p>',
]);
```

The service provider binds `Unitpost\Client` from `UNITPOST_API_KEY` / `config/unitpost.php`.

`Unitpost::sms()` is the SMS channel (send, get, list, brands, numbers, contact SMS consent). Available on paid plans: on the free plan `send` returns a `403` with code `limit_reached`, while the reads keep working.

`Unitpost::contactTags()` manages contact tags (`list`, `listAll`, `create`, `get`, `update`, `delete`); `Unitpost::contacts()` reads and changes one contact's tags (`listTags`, `updateTags`), adds and removes tags on up to 1,000 contacts or a whole segment (`setTags`, a background job), and lists a contact's orders from connected stores (`listOrders`). `Unitpost::products()` and `Unitpost::collections()` search the stores' catalog (`search`). `Unitpost::segments()` lists ready-made segments (`listStarters`); `Unitpost::events()` records up to 500 events in one call (`emitBatch`); `Unitpost::sms()` says whether the workspace can text a country now (`readiness`). Connected stores and revenue attribution: `Unitpost::integrations()` (`connections`, `deliveries`, `imports`) and `Unitpost::attribution()` (`settings`, `report`, and `list`, `listAll`, `get` for the orders behind the revenue figures).

`Unitpost::contacts()->checkEmail()` tells whether an email address is real (UnitGuard), and `Unitpost::contacts()->checks` checks many contacts (`create`, `start`, `get`, `list`, `listAll`, `cancel`): creating a check counts and prices it for free, starting it costs money.

`Unitpost::email()->campaigns->send` sends a campaign over several days when its body has `pace`, `Unitpost::email()->campaigns->listParts` reads the parts with their results, and `Unitpost::email()->campaigns->changePace` changes the ones that wait. `Unitpost::email()->campaigns->changeTemplate` gives the people who still wait another template, and `Unitpost::email()->campaigns->createFollowUp` makes a follow-up for people who joined after the campaign.

`Unitpost::email()->deliverability->get` reads how one sending domain's mail is arriving: its score, what to do first, each mail provider and how many emails it can safely send today (advice, nothing is refused above it). `Unitpost::email()->deliverability->warmup->update` turns its warmup on or off, and `Unitpost::email()->deliverability->todos->update` hides one of its to-dos for a while or brings it back. `Unitpost::email()->deliverability->leaveOut->update` chooses whom your marketing leaves out because of the address, and `Unitpost::email()->deliverability->providers->get` reads one mail provider in detail. All of them are in beta: fields may be added, none is removed without notice.

## Organization keys

A platform that gives each of its customers a Unitpost workspace uses an organization key (`ok_live_…`, made by an Owner or Admin in the dashboard under Organization → API). Set `UNITPOST_ORG_KEY` and `UNITPOST_ORGANIZATION_ID` (`org_…`); the provider binds `Unitpost\OrganizationClient` from `org_key` and `organization_id` in `config/unitpost.php`, built only when first used, so an app without them boots as usual. The key is never read from `UNITPOST_API_KEY`.

```php
use Unitpost\Laravel\Facades\UnitpostOrganization;

$ws = UnitpostOrganization::workspaces()->create(['name' => 'Acme', 'external_id' => 'cust_42']);
$key = UnitpostOrganization::workspaceKeys()->create($ws->data['id'], ['name' => 'backend']); // secret in this answer only
$acme = new \Unitpost\Client(['apiKey' => $key->data['key']]); // work inside that workspace
```

| Accessor | Methods |
| --- | --- |
| `workspaces()` | `list`, `listAll`, `create`, `get`, `update`, `close`, `restore` |
| `workspaceKeys()` | `create($workspaceId, $body)` |
| `webhooks()` | `list`, `listAll`, `create`, `get`, `update`, `delete`, `rotateSecret`, `test`, `listDeliveries` (needs `organizations:write`), `listAllDeliveries`, `replayDelivery`, `flush`, `verify` |
| `usage()` | `list`, `listAll` |
| `planQuotes()` | `create`, `get`, `confirm` |
| `sharedPlan()` | `get`, `listWorkspaces`, `addWorkspace`, `updateWorkspace`, `removeWorkspace` |

`Unitpost::…` (the workspace facade) has none of these.

`Unitpost::automations()` is the PHP SDK's automations resource: build, check, publish and run automations (`create`, `validate`, `simulate`, `publish`, `enroll`, `listRuns`, `listRunsForContact`, `stats`, …). Writes that can send need `automations:publish`. `Unitpost::events()->emit($body)` records a custom event for a contact (needs `events:emit`, which a Sending key created before automations launched doesn't have) and starts the automations that listen for it.

## Retries

The client is the PHP SDK's, with its defaults: `429`, `5xx` and transport errors (timeouts, network failures) are retried up to 2 times (3 attempts in all). When the error response carries a `Retry-After` header (a `429` always does), the client waits that long, read as seconds or an HTTP date and capped at 20 seconds. Otherwise it waits with exponential backoff and full jitter: a random time up to 500 ms × 2^attempt, also capped at 20 seconds. Client errors (`401`/`403`/`404`/`409`/`422`) are never retried. Only `GET`s and writes that carry an idempotency key (`email()->send`, `email()->batch` and `sms()->send` always do) are retried; any other write without a key is sent once. A `429` that is a sending cap (`quota_exceeded`, which is also the account review's daily cap with `details[].code` `risk_throttled`, or `overage_cap_exceeded`) is returned at once, not retried: it clears in hours, not seconds. When the retries run out, `$result->error->retryAfterSeconds` is the server's `Retry-After` in whole seconds (null when it sent none), so you can schedule the next try.

`config/unitpost.php` has no retry settings. To change them, bind your own client in a service provider's `register()` method; the facade resolves `Unitpost\Client` from the container. The options are the PHP SDK's `maxRetries`, `retryBaseDelay` and `maxRetryDelay` (delays in milliseconds):

```php
use Unitpost\Client;

$this->app->singleton(Client::class, fn () => new Client([
    'apiKey' => config('unitpost.api_key'),
    'baseUrl' => config('unitpost.base_url'),
    'maxRetries' => 0, // no retries at all
]));
```

## Start an automation from your app

An automation is a journey (a trigger, then waits, branches and sends) that you build once. Your backend then starts it for each contact by emitting the event it listens for, and its runs show what happened to each one. Drafts, validation and dry runs never send; publishing makes it live. Emitting needs a key with `events:emit` (a Sending key created before automations launched doesn't have it: create a new one), and publishing needs `automations:publish`.

```php
use Unitpost\Laravel\Facades\Unitpost;

// 1. Build it once: a draft from a blueprint, checked, then published.
$draft = Unitpost::automations()->create([
    'name' => 'Abandoned cart',
    'blueprint' => 'abandoned-cart', // automations()->blueprints() lists each one and its params
    'blueprint_params' => [
        'from' => 'Acme <hello@mail.acme.com>', // an address on a verified domain
        'template_reminder' => 'tmpl_...', // the reminder's template
    ],
])->data;

$check = Unitpost::automations()->validate($draft['id'])->data;
if (!$check['ok']) {
    print_r($check['errors']); // each with code, node_id and path
}

Unitpost::automations()->publish($draft['id']); // live: from now on it can send

// 2. Your backend emits the event. Every live automation listening for it starts a run.
Unitpost::events()->emit([
    'name' => 'cart.updated',
    'email' => 'jane@example.com',
    'data' => ['cart_url' => 'https://shop.acme.com/cart/42'],
]);

// 3. See the runs, and why one failed.
foreach (Unitpost::automations()->listRuns($draft['id'], ['status' => 'failed'])->data['data'] as $r) {
    $run = Unitpost::automations()->getRun($r['id'])->data;
    foreach ($run['steps'] as $step) {
        if ($step['error']) {
            echo "{$run['id']} {$step['node_id']}: {$step['error']}\n";
        }
    }
    // Once the cause is fixed: Unitpost::automations()->retryRun($run['id']);
}
```

The CLI does the same: `unitpost automations create --body @automation.json`, `unitpost automations validate <id>`, `unitpost automations publish <id>`, `unitpost events emit --name cart.updated --email jane@example.com`, `unitpost automations list-runs <id> --status failed` and `unitpost automations get-run <run_id>`.

## Receive a text and answer it

US toll-free, 10DLC and Canadian numbers take replies (`two_way` is true on `Unitpost::sms()->numbers()`). Subscribe a webhook to `sms.received`, skip STOP and texts Unitpost already answered, read the conversation with `participant`, and answer without `from` so the reply leaves from the number they texted.

New endpoints get their events in batches, `{ batch_id, events }` with up to 100 events a request, unless you create them with `batched: false`. `webhookEvents` gives a verified request's events as a list for either format.

```php
use Illuminate\Http\Request;
use Unitpost\Laravel\Facades\Unitpost;
use function Unitpost\webhookEvents;

// routes/web.php (exclude it from CSRF), subscribed to sms.received.
Route::post('/webhooks/unitpost', function (Request $request) {
    $payload = Unitpost::webhooks()->verify(
        $request->getContent(), // the RAW body
        config('services.unitpost.webhook_secret'), // whsec_…; set from env('UNITPOST_WEBHOOK_SECRET') in config/services.php
        $request->headers->all(),
    );
    foreach (webhookEvents($payload) as $event) {
        $reply = $event['data'];
        if ($event['type'] !== 'sms.received' || $reply['keyword'] === 'OPT_OUT' || $reply['auto_replied']) {
            continue; // not a reply, STOP, or already answered
        }

        // The whole conversation with this person, both directions, newest first.
        $history = Unitpost::sms()->list(['participant' => $reply['from'], 'limit' => 20]);
        $answer = yourAgent($history->data, $reply['body'] ?? '');

        // No 'from': the answer goes out from the number they texted.
        Unitpost::sms()->send(['to' => $reply['from'], 'body' => $answer]);
    }
    return response()->noContent();
});
```

Docs: https://www.unitpost.com/docs
