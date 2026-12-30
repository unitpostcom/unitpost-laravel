# Changelog

Notable changes to the Unitpost Laravel SDK. Changes to the API itself (new
operations, new fields, behavior changes) are in the API changelog:
https://www.unitpost.com/docs/changelog.

To release, move the `Unreleased` items under a `## X.Y.Z` heading in the same
change that bumps the version (docs/sdk/RELEASING.md).

## Unreleased

## 0.14.0

- New: `email->templates->getVersion($id, $version)` reads one version of an email template with its subject and body, before you restore it.
- New: `status` on `email->campaigns->list` and `sms->campaigns->list`: only the campaigns in these states, comma-separated (`scheduled,paused`).
- New: `archived` on `segments->update`, `email->topics->update` and `sms->topics->update`: `false`, sent alone, restores one within 30 days.
- Docs: the README's webhook examples read a batched request (`{ batch_id, events }`, what a new endpoint gets) as well as a single event.

## 0.13.0

- Docs: a workspace has one brand. `brandKits->create($body)` names it while it is empty and is a `403 limit_reached` once it is set up; `brandKits->import($body)` without a `brand_kit_id` is a `409` then.
- Added: the attribution settings read takes `expand: "choices"` for the reporting currencies and the custom events a conversion can count.
- Docs: the revenue report takes `grain` (`day`, `week`, `month`) with `tz` for a `series` of the period, and `top_limit` (1–100) for longer top lists.
- Added: `Unitpost::contactFields()->get($id, ['expand' => 'used_in'])` (from the PHP SDK) also returns `used_in`: every template, unsent campaign and automation that reads the field. It needs `templates:read`, `campaigns:read` and `automations:read` besides `contacts:read`.
- Added: `Unitpost::email()->deliverability->get(['domain_id' => ...])` (from the PHP SDK): how one sending domain's mail is arriving, with its score, what to do first, each mail provider and how many emails it can safely send today (advice, nothing is refused above it). `Unitpost::email()->deliverability->warmup->update($body)` turns the domain's warmup on or off, and `Unitpost::email()->deliverability->todos->update($body)` hides one of its to-dos for a while or brings it back. In beta: fields may be added, none is removed without notice.
- Added: `Unitpost::email()->deliverability->leaveOut->get()` reads whom your marketing leaves out because of the address (typos, temporary inboxes, a mail provider for a while), and `Unitpost::email()->deliverability->leaveOut->update($body)` changes it; `dry_run` only counts. `Unitpost::email()->deliverability->providers->get('gmail')` reads one mail provider in detail, and `Unitpost::contacts()->keepAddress($id, ['keep' => true])` sends marketing to one contact in spite of what its checks found. In beta: fields may be added, none is removed without notice.
- Added: `Unitpost::email()->campaigns->send($id, ['pace' => ...])` (from the PHP SDK) sends one campaign over several days: `['mode' => 'safe']`, `['mode' => 'fixed', 'per_day' => 500]`, or days of your own with `['mode' => 'custom', 'parts' => [...]]`. `validate($id, ['pace' => ...])` shows the days first, `listParts($id)` lists the parts with their `stats`, and `changePace($id, $pace)` changes the ones that still wait (`['mode' => 'all']` sends to everybody who still waits, now).
- Added: `Unitpost::email()->campaigns->changeTemplate($id, $body)` (from the PHP SDK) gives everybody who still waits for such a campaign, or for a paused one, another template, subject or preview text; `listTemplates($id)` lists the templates it went out with, and which part used which. `getFollowUp($id)` says how many people joined the segment since, and `createFollowUp($id)` makes a sent or canceled campaign's follow-up: a draft that skips everyone it reached.
- Added: `Unitpost::contacts()->checkEmail(['email' => ..., 'deep_check' => true])` checks whether an email address is real; `Unitpost::contacts()->cancelEmailCheck($id)` stops a contact's check. `Unitpost::contacts()->checks` checks many contacts: `create()`, `start()`, `get()`, `list()`, `listAll()`, `cancel()`, all from the PHP SDK. Create counts and prices it for free, start runs it and costs money. `create()` and `update()` take `deep_check`.

## 0.12.0

- Added: `sms->campaigns->stats($id)` and `sms->campaigns->listStats($ids)` (from the PHP SDK): an SMS campaign's results, or those of up to 100 campaigns at once: texts sent, delivered and failed, recipients skipped, texts held by quiet hours, tracked-link taps, segments billed, the delivery and click rates, and revenue.
- Added: `Unitpost::attribution()->list()`, `->listAll()` and `->get($id)` (from the PHP SDK): the orders behind every revenue figure, each with the message credited with it.

## 0.11.0

- `Unitpost::apiKeys()` loses `create()` and `delete()` once you're on the PHP SDK release that removes them: creating and revoking keys needs a signed-in dashboard session, so with an API key they were always refused.
- Errors from the facade carry `retryAfterSeconds` (the server's `Retry-After` in whole seconds on a 429/503, so you can schedule the next try after the SDK's retries run out) once you're on the PHP SDK release that adds it.

## 0.10.0

- Requires `unitpost/unitpost` `^0.10.0` (was `^0.9.0`): the PHP SDK there adds connected stores and revenue attribution (`integrations`, `attribution`), contact tags (`contactTags`, `contacts->listTags()`, `updateTags()`, `setTags()`), `contacts->listOrders()`, `products->search()` and `collections->search()`, `segments->listStarters()`, `events->emitBatch()` and `sms->readiness()`.

## 0.9.0

- Requires `unitpost/unitpost` `^0.9.0` (was `^0.8.0`): the PHP SDK there adds `contacts->bulkDelete()`, `suppressions->bulkDelete()` and the CSV file import calls (`createImportUpload`, `startImport`, `refreshImportUpload`).

## 0.8.0

- Requires `unitpost/unitpost` `^0.8.0` (was `^0.7.0`): the PHP SDK's contacts list takes `email` there (the contact with exactly that address, or an empty list).
- `GET /contacts` now refuses a filter value it can't apply (a `422` naming the parameter, a `404` for a segment that isn't in the workspace) instead of dropping it, so a bad filter raises an error rather than listing every contact: see the API changelog for 2026-12-03.
- `GET /email`, `GET /email/stats`, `GET /sms`, `GET /suppressions` and the webhook delivery logs refuse a filter value they can't apply the same way (a `422` naming the parameter; a `404` for a campaign, batch, contact, domain or organization workspace that isn't there) instead of dropping it, and `GET /email/stats` refuses a period that doesn't add up: see the API changelog for 2026-12-03.
- A `q` that is a whole email address or a whole E.164 number now matches that one exactly on `GET /contacts`, `POST /contacts/export`, `GET /email`, `GET /email/threads`, `GET /suppressions`, `GET /sms` and an SMS campaign's recipients, and the response's `Unitpost-Warning` header says so. To match part of an address or number, as before, search a fragment: the domain (`@acme.com`) or the part before the `@`, or fewer digits without the `+`.
- Every list answers an id filter that isn't in the workspace with a `404` (`GET /sms`, the email and SMS campaign lists, `GET /email/senders`, `GET /email/received`, `GET /logs` and an automation's runs), and a malformed or blank id filter with a `422` on every list (`GET /activity` included), so it raises an error instead of returning an empty list or every row: see the API changelog for 2026-12-03.

## 0.7.0

- Requires `unitpost/unitpost` `^0.7.0` (was `^0.6.0`): a Laravel app reaches the automations and events resources the PHP SDK gained in 0.7.0 only through this release.
- `Unitpost::automations()` and `Unitpost::events()` (from the PHP SDK's new
  `automations` and `events` resources). `automations()` creates,
  reads, updates, deletes, validates, simulates, publishes, pauses, resumes,
  unpublishes, archives and unarchives automations (`atm_` ids), and lists, reads, enrolls,
  previews, cancels, skips a wait of and retries their runs (`run_` ids),
  counts them (`stats`), lists one contact's (`listRunsForContact`) and stops
  them (`cancelRunsForContact`, in every automation or the ones listed);
  `create`, `publish` and `enroll` mint an idempotency key when you pass
  none. `events()->emit($body, $idempotencyKey)` records a custom event for
  a contact and `events()->listDefinitions()` lists the event names and
  payload keys this workspace has sent.
- `delete` removes an automation for good. To keep one restorable, call
  `archive` instead (`POST /automations/{id}/archive`) and `unarchive` to
  bring it back.
- Errors from the facade carry `docUrl` (the API's `error.doc_url`, a link to the guide that fixes the error) once you're on the PHP SDK release that adds it.
- A `429` sending cap (`quota_exceeded`, which is also the account review's daily cap with `details[].code` `risk_throttled`, or `overage_cap_exceeded`) is returned at once instead of retried: it clears in hours, so a retry only repeated the answer after a wait. A request-rate `429` still retries.

## 0.6.0

- Requires `unitpost/unitpost` `^0.6.0` (was `^0.5.0`): a Laravel app reaches every operation the PHP SDK gained in 0.6.0 only through this release.
- Set one custom field on many contacts (from the PHP SDK, through `Unitpost::contacts()`): `contacts()->setField($body, $idempotencyKey)` (`key`, `value`, (exactly one of `contact_ids` or `emails`, up to 1,000, or `segment_id`; `only_empty` keeps the values contacts already have). It answers the job (202); follow it with `jobs()->get($id)`. The SDK mints an idempotency key when you pass none, so a retry answers the same job. Needs `contacts:write` (a segment also `segments:read`). `segments()->addMember` also takes a list (`contact_ids` or `emails`, up to 1,000).

## 0.5.0

- Requires `unitpost/unitpost` `^0.5.0` (was `^0.4.0`): a Laravel app reaches every operation the PHP SDK gained in 0.5.0 only through this release.
- `UnitpostOrganization::sharedPlan()`, from the PHP SDK: `get`, `listWorkspaces`, `addWorkspace`, `updateWorkspace`, `removeWorkspace` (the organization's shared plan; adding and removing take an optional idempotency key, or the SDK mints one). Reads need `organizations:read`; the three writes need `organizations:billing`. Buying, upgrading or ending the shared plan stays in the dashboard.
- SMS tags (from the PHP SDK): `'tags' => [['name' => …, 'value' => …]]` in `Unitpost::sms()->send`'s body (up to 10) and the `tag` filter on `list` / `listAll` (`tag` is `name:value`; several comma-separated must all match; received texts have none).
- `UnitpostOrganization::webhooks()->listAll()`, `->listAllDeliveries($webhookId)` and `UnitpostOrganization::usage()->listAll()` (pages by `workspace_id`), from the PHP SDK. The delivery log needs `organizations:write`.
- `Unitpost::spendCaps()` (new, ADR-0172): the workspace's monthly spend caps. `get` reads the SMS-purchase cap, its `max_cents` and what it counted this UTC month; `update` sets or clears it and needs `spend_caps:write`, which no key preset includes. A workspace its organization pays for answers `403 billed_by_organization`.
- `UnitpostOrganization` facade and a lazily built `Unitpost\OrganizationClient` binding (ADR-0171), from the PHP SDK's new organization client: `UnitpostOrganization::workspaces()`, `workspaceKeys()`, `webhooks()`, `usage()`, `planQuotes()`. Config keys `org_key` (`UNITPOST_ORG_KEY`) and `organization_id` (`UNITPOST_ORGANIZATION_ID`); an app without them boots as usual and the workspace facade is unchanged.
- `Unitpost::sms()->addContact`, `listJoinKeywords`, `addJoinKeyword`, `removeJoinKeyword`: add a texter as a contact and manage text-to-join keywords.
- `SmsFailureCode` gains `sms_not_in_plan`: SMS wasn't on the plan when a text was due (the paid plan ended after its grace, or the plan is 100% discounted). Not charged.
- SMS numbers and registrations, start to finish (ADR-0160, 2026-11-12):
  `Unitpost::sms()->getNumber`, `releaseNumber` (permanent);
  `Unitpost::sms()->registrations`: `get`, `remove` (a 10DLC setup with no
  number) and `replace` (an approved brand registration).
- Files and SMS onboarding by API (ADR-0159, 2026-11-12), from the PHP SDK:
  - `Unitpost::files()` (new): `list(['purpose' => ...])`, `create($body,
    $idempotencyKey)`, `get($id)`, `delete($id)`. A file (`file_` id) is
    bytes handed to the API for one `purpose` (`sms_opt_in_evidence`,
    `sms_document`, `image`), used by `file_id` and expiring after 24 hours.
  - `Unitpost::sms()`: a brand's documents (`listBrandDocuments`,
    `addBrandDocument`, `getBrandDocument`, `removeBrandDocument`,
    `brandDocumentUrl`) and `resubmitNumber` for a toll-free verification
    carriers sent back; `Unitpost::sms()->registrations`: `resubmit` and
    `requestNumber`. Every new write mints an Idempotency-Key when you don't
    pass one.
- The SMS list takes `sender_id`, a number's `snum_…` id: that number's
  texts, both directions. A value it can't apply is ignored and named in the
  `Unitpost-Warning` response header; `Unitpost-Strict: true` refuses it.
- `Unitpost::sms()->quotes` (from the PHP SDK's new `sms->quotes` resource):
  `create($body)`, `get($id)` and `confirm($id, $body, $idempotencyKey)` buy
  SMS carrier resources (`squote_` ids): register a 10DLC brand, vet it,
  register a campaign, order a number. `create` prices the order and binds
  what it buys (the brand's and program's content, the price) and returns
  `due_now_cents`, `monthly_cents`, `line_items` and a single-use
  `confirm_token` (`sqct_`), only in that response; a quote lasts 10 minutes
  and charges nothing. The confirm places the order at that price, or answers
  `409` when the price or content changed. It needs `sms:purchase`, which no
  key preset includes, and the workspace owner's monthly cap for SMS purchases
  by API (no cap set refuses it). Show the person the price and get their yes
  before confirming.
- `Unitpost::logs()->list($params)` (from the PHP SDK's new `logs`
  resource): the workspace's API request log, newest first and
  cursor-paginated (`rlog_` ids). Each row is one call: `method`, `path`,
  `status`, `duration_ms`, `api_key_id` and its `request_id` (the
  `x-request-id`), never the caller's IP or a body; rows are kept 30 days.
  Filters: `status` (a code or `2xx`…`5xx`), `api_key_id`, `method`,
  `path_prefix`, `request_id`, `created_after`, `created_before`. It needs
  `apikeys:read`, which no key preset includes.
- Opt many contacts out of a topic at once (from the PHP SDK, through
  `Unitpost::email()` and `Unitpost::sms()`): `email()->topics->optOut($id,
  $body, $idempotencyKey)` and `sms()->topics->optOut(...)` (exactly one of
  `contact_ids` or `emails`, up to 1,000, or `segment_id`). They answer the
  job (202); follow it with `jobs()->get($id)`. An idempotency key is minted
  when you pass none, so a retry answers the same job. There is no bulk
  opt-in. Needs `topics:write` (a segment also `segments:read`).
- `sms->registrations->list($params)`, `sms->testDestinations->list($params)`,
  `sms->consentSetups->list($params)`, `sms->billing->listResources($params)`
  and `sms->messagingPrograms->list($params)` take `limit`, `after` and
  `before` (from the PHP SDK, through `Unitpost::sms()`): the five lists are
  cursor-paginated, newest first.
- The activity log, an API key's usage, several topic preferences at once and
  list search (from the PHP SDK, through `Unitpost::workspace()`,
  `Unitpost::apiKeys()`, `Unitpost::email()` and `Unitpost::sms()`).
  `workspace()->listActivity($params)` and `listAllActivity`: the workspace's
  activity log, newest first (cursor-paginated on `act_` ids): what changed,
  when, who (`actor.name`) and, for a change over the API, MCP or Ask Unit,
  how (`actor.via`, with the API key). Narrow it with `subject` (and
  `subject_id`), `contact_id`, `campaign_id`, `q` and `channel` `'email'` (an
  unknown key is a `422`). It needs `activity:read`. `apiKeys()->usage($id)`:
  a key's requests in the last 24 hours (`requests_24h`, `client_errors_24h`,
  `server_errors_24h`, `rate_limited_24h`) and `last_used_at`.
  `apiKeys()->list()` now also works with an API key or an MCP sign-in (it was
  dashboard-session only); with one, `list` and `usage` need `apikeys:read`.
  Creating and revoking keys stay in the dashboard. No key preset includes
  `activity:read` or `apikeys:read`.
  `email()->topics->updateTopics($contactId, ['topics' => [['topic_id' =>
  ..., 'subscribed' => ...]]])` (`PATCH /contacts/{id}/topics`, up to 50)
  changes several of a contact's preferences at once, leaves the others as
  they are, and answers the list (`object` `list`, `data`); `setTopic` is
  unchanged. `email()->list($params)` and `listAll` take `q`
  (an exact recipient, or part of the subject or the sender), `source` (`api`,
  `smtp`, `test`, `batch`, `campaign` or `reply`) and `outcome` (`delivered`,
  `opened`, `clicked`, `unsubscribed`, `bounced`, `complained`, `failed` or
  `pending`; with `campaign_id`, who opened or clicked it).
  `sms()->list($params)` and `listAll` take `q` (the message text, or 3 or
  more digits of either number) and `type` (`transactional` or `marketing`). A
  `q`, `source`, `outcome` or `type` value the API can't apply is ignored and
  named in the `Unitpost-Warning` response header; `Unitpost-Strict: true`
  refuses it.
- List filters and a stats period (from the PHP SDK, through the `Unitpost`
  facade). `suppressions()->list($params)` and `listAll` take `q` (part of the
  address), `reason`, `created_after` and `created_before` (`scope` stays,
  deprecated). `webhooks()->listDeliveries($id, $params)` and
  `listAllDeliveries` take `status` (comma-separated, e.g.
  `'failed,exhausted'`) and `event_type`. `email()->stats($params)` keeps
  `days` and takes a period instead: `from` / `to`, with `grain` (`5m`, `1h`
  or `1d`) and `tz` for `series`, the send volume per bucket, and `domain_id`
  for one sending domain. These lists ignored the filters before, so a value
  the API can't apply is ignored and named in the `Unitpost-Warning` response
  header; `Unitpost-Strict: true` refuses it. Responses: `webhooks()->get()`
  adds `backlog` (`queued`, `failed`: what a flush would send);
  `email()->stats()` adds the permanent and transient bounces, `suppressed`,
  `unsubscribed`, `rates.unsubscribe`, `domain_id`, `from`, `to` and `series`;
  topics add `subscriber_count` and `unsubscribed_count`; `usage()->get()`
  adds the plan's `limits` and `features`.
- Who is calling, an email's events, a received email's original and
  template rendering (from the PHP SDK, through `Unitpost::workspace()` and
  `Unitpost::email()`). `workspace()->whoami()`: the workspace, the
  credential (an API key or an OAuth sign-in, never its secret), its
  `capabilities` and the workspace's rate limit; any valid credential may
  call it, so call it first to see what a key may do.
  `email()->listEvents($id, ['limit' => ..., 'after' => ..., 'before' => ...])`:
  one email's delivery events, oldest first, with each event's detail under
  the webhook's names (cursor-paginated on `emev_` ids; no `listAll`).
  `email()->receivedRaw($id)`: a signed URL (about 5 minutes) to a received
  message's original `.eml`, the way to read a body over 256 KB; a copy of
  your own send is a `403`.
  `email()->templates->render($id, ['variables' => ..., 'subject' => ..., 'contact_id' => ...])`:
  the subject, HTML and text a send would carry, and its
  `missing_variables`; it sends and stores nothing, so it takes no
  idempotency key, and the body is optional. `listEvents` and `receivedRaw`
  need `emails:read`; `render` needs `templates:read`.
- SMS brands and registrations. On `sms`:
  `createBrand([...], $idempotencyKey)`, `getBrand($id)` and
  `updateBrand($id, [...])` (send `['archived' => ...]` alone to archive or
  restore). A new resource on `sms`: `sms->registrations->list()` (from the
  PHP SDK, through `Unitpost::sms()`), which is cursor-paginated (no
  `listAll`). Creating a brand is free and makes no carrier call; its tax id
  is write-only (read back as `tax_id_on_file`), and a locked
  brand refuses carrier-field edits with `409 brand_locked`. The reads need
  `sms:read`; the brand writes need `sms:manage`. Registering a brand with
  carriers (a paid step), ordering numbers and a brand's documents stay in
  the dashboard.
- SMS setup. On `sms->templates`: `usage($id)` and
  `testSend($id, ['to' => ..., 'variables' => ..., 'sender_id' => ...], $idempotencyKey)`.
  Four new resources on `sms`:
  `sms->messagingPrograms->list(['archived' => true])`,
  `create([...], $idempotencyKey)`, `get($id)`, `update($id, [...])`,
  `delete($id)` (it archives) and `duplicate($id, $idempotencyKey)`;
  `sms->testDestinations->list()` and `delete($id)`;
  `sms->consentSetups->list()`; and `sms->billing->listResources()` (from the
  PHP SDK, through `Unitpost::sms()`). These four lists are cursor-paginated
  (no `listAll`). A test text goes only to the simulator or a verified test
  number, and is billed like any text. The reads need `sms:read`
  (`usage` needs `templates:read`); the test send needs `sms:send`; the
  program writes and removing a test number need `sms:manage` (FULL keys have
  it, SENDING keys don't). Ordering numbers, sender
  registrations and payments stay in the dashboard.
- Brand Kit writes and imports on `brandKits`:
  `brandKits->create(['name' => ..., 'make_default' => ...])`,
  `brandKits->update($id, [...])`, `brandKits->delete($id)`,
  `brandKits->reset($id)`, `brandKits->setDefault($id)` and
  `brandKits->addGraphic($id, ['url' => ..., 'role' => ..., 'label' => ...])`;
  `brandKits->import([...])`,
  `brandKits->getImport($id)`, `brandKits->acceptImport($id, [...])` (the body
  is optional) and `brandKits->cancelImport($id)` (from the PHP SDK, through
  `Unitpost::brandKits()`). An import builds a profile from a website (`url`)
  or the brand's own words (`text`) in the background (`202`; follow it with
  `getImport`). By default it is applied when it lands; with
  `'review' => true` it stops at a proposal for `acceptImport`. Deleting the
  last profile is a `409` (reset it instead). `addGraphic` brings an image
  from a public https URL into the image library and pins it. The writes, and
  starting, accepting or canceling an import, need the `branding:write`
  capability, which no key preset grants: tick it on the key. The reads stay
  `templates:read`.
- Three new resources. Image library:
  `libraryImages->list(['limit' => ..., 'after' => ..., 'before' => ...])`,
  `libraryImages->listAll()`,
  `libraryImages->create([...], $idempotencyKey)`,
  `libraryImages->get($id)`, `libraryImages->update($id, ['alt' => ...])`
  and `libraryImages->delete($id, $force)`. Branding: `branding->get()`,
  `branding->update([...])`, `branding->setLogo([...])` and
  `branding->removeLogo()`. Workspace:
  `workspace->update(['name' => ...])`, `workspace->setImage([...])` and
  `workspace->removeImage()` (from the PHP SDK; the facade's docblock names
  `libraryImages()`, `branding()` and `workspace()`). The library holds the
  images a template embeds: an image's `path` (`/img/…`) goes in a
  template's `<Image src>`. `create` uploads from a public https `url` or
  base64 `data` (PNG, JPEG, GIF or WebP, up to 5 MB) and takes an
  `$idempotencyKey`, minted when you don't pass one, so a retried upload
  stores one image. Deleting an image that a template, a campaign or sent
  mail uses is a `409` `resource_in_use` unless you pass `$force = true`
  (sent as `?force=true`). `branding` is the look of marketing emails'
  footer and the hosted unsubscribe page, as Settings → Brand shows it
  (`null` restores a default). `workspace` renames the workspace and sets
  its image. `removeLogo` and `removeImage` answer the updated object. The
  branding writes and every `workspace` call need the `branding:write`
  capability, which no key preset grants: tick it on the key.
- Jobs: `jobs->list(['status' => ..., 'kind' => ..., 'limit' => ..., 'after' => ..., 'before' => ...])`,
  `jobs->cancel($id)`, `jobs->retry($id)` and `jobs->download($id)`.
  Contacts: `contacts->export(['q' => ..., 'status' => ..., 'segment_id' => ...])`
  (the filters of `contacts->list`). Segments: `segments->preview($id)`,
  `segments->previewFilter(['filter' => ...])`, `segments->allContacts()` and
  `segments->updateMember($id, $contact, ['subscribed' => ...])`.
  `export` starts a background job that writes a CSV of every contact, or
  of the ones the filters match (one export at a time: another while it runs
  is a `409`); follow it with `jobs->get`, then `jobs->download` gives a signed URL to
  the file that expires in 5 minutes. `jobs->list` lists your background jobs;
  `cancel` stops a queued or running one, and `retry` resumes a `FAILED`
  one from where it stopped. `preview` and `previewFilter`
  count who a saved segment or an unsaved filter reaches and how many of them
  a campaign would mail; nothing is saved. `allContacts` returns the
  managed "All subscribed contacts" segment, made the first time you ask.
  `updateMember` opts a member out of a static segment's sends, or back
  in, without removing it. None of these takes an idempotency key.
- Webhooks: `webhooks->replayDelivery($id, $deliveryId)` and
  `webhooks->flush($id, ['include_failed' => ...])`. Email:
  `email->retry($id, $idempotencyKey)` and
  `email->listBatches(['limit' => ..., 'after' => ..., 'before' => ...])`.
  Domains: sender addresses with
  `email->domains->listSenders(['domain_id' => ..., 'limit' => ..., 'after' => ..., 'before' => ...])`,
  `createSender(['address' => ..., 'display_name' => ...])`, `getSender($id)`,
  `updateSender($id, ['display_name' => ...])` and `deleteSender($id)` (from
  the PHP SDK).
  `replayDelivery` delivers one event again with the same event id, and `flush`
  delivers the deliveries held while a webhook was suspended (with
  `include_failed`, also the ones that failed for good); both need the
  webhook enabled (`409` otherwise). `retry` sends a failed email again on
  the same id (an email that can't be retried is a `409` saying why); it
  sends real email, so it takes an idempotency key and generates one when you
  don't pass it. `listBatches` lists your batch sends with the same
  rollup as `getBatch`. A
  sender is a saved From address on one of your domains; saving a mailbox
  that is already saved there is a `409`.
- Email templates:
  `email->templates->duplicate($id, ['name' => ...], $idempotencyKey)`,
  `email->templates->fromLibrary(['slug' => ..., 'name' => ...], $idempotencyKey)`,
  `email->templates->usage($id)`,
  `email->templates->listVersions($id, ['limit' => ..., 'after' => ...])` and
  `email->templates->restoreVersion($id, $version)`.
  `duplicate` copies a template into a new draft, and `fromLibrary` adds a
  gallery email as a draft Design template (the ones marked for paid plans are
  `403 limit_reached` on the free plan); both take an idempotency key and
  generate one when you don't pass it. `usage` says what uses a template and
  whether an edit would be accepted now. `listVersions` pages by version
  number: pass the last row's `version` as `after`. `restoreVersion` puts a
  version back and is refused with `409` while a live campaign renders the
  template.
- Inbox conversations: a new `email->threads` resource with
  `list(['q' => ..., 'limit' => ..., 'after' => ...])`,
  `get($id)`, `delete($id)` and
  `reply($id, $body, $idempotencyKey)` (from the PHP SDK). A conversation is a
  received message plus the replies and forwards sent from it, as Emails →
  Received shows them. `list` pages with `next_cursor` (pass it as `after`; it
  is not a row id); `delete` erases the received messages for good. `reply` replies, replies all or forwards one
  received message and sends real email, so it takes an idempotency key and
  generates one when you don't pass it.
- Email campaigns: `email->campaigns->stats($id)`,
  `email->campaigns->listStats($ids)`,
  `email->campaigns->listRecipients($id, ['status' => ..., 'limit' => ..., 'after' => ...])`,
  `email->campaigns->listAffected($id)`,
  `email->campaigns->removeAffected($id)` and
  `email->campaigns->requestReview($id)`. SMS campaigns:
  `sms->campaigns->listRecipients($id, ['limit' => ..., 'after' => ..., 'before' => ..., 'q' => ...])`
  (from the PHP SDK). `stats` reads a campaign's results: delivered, unique
  opens and clicks, unsubscribes, bounces, complaints and their rates.
  `listStats` reads them for up to 100 campaigns at once. On an email
  campaign, `listRecipients` lists who a send now would reach and why any
  other member would be left out; pass the page's `next_cursor` as `after` for
  the next page. After an automatic quality pause, `listAffected` lists the
  hard-bounced and complained addresses, `removeAffected` takes them out of
  the campaign's static segment, and `requestReview` asks for the review a
  repeat pause needs before `resume`. Both are safe to repeat: a second call
  removes no one and notifies no one. On an SMS campaign, `listRecipients`
  lists how each recipient fared, with `skipped_by_reason` counts for the
  whole campaign.
- Contacts: `contacts->addresses($idOrEmail)`,
  `contacts->activity($idOrEmail, ['limit' => ...])`,
  `contacts->listSegments($idOrEmail)` and `contacts->retryImport($id)` (from
  the PHP SDK). SMS:
  `sms->requestSmsOptIn($contactId, ['phone' => ...], $idempotencyKey)`.
  `requestSmsOptIn` texts the contact a request to reply
  YES to confirm marketing texts. It sends a real text, so it sends the
  idempotency key you pass, or one it makes up, and a retry returns the same
  text instead of sending another.
- Contacts carry `phone`, their SMS number in E.164, on create, update and
  read. `null` on update removes the number only with the `Unitpost-Strict: true` header; without it the number is kept and the response warns. Setting it records no SMS
  consent: record that with `sms->recordSmsConsent`.
- `contacts->list` / `contacts->listAll` take `q`, `status` (`subscribed` |
  `unsubscribed`), `phone` (`has` | `none`), `segment_id` and
  `segment_subscription` (`subscribed` | `opted_out`) in `$params`;
  `email->list` / `email->listAll` take `to` and `contact_id`.
- Email and SMS campaigns: `unschedule($id)` and `duplicate($id, ['name' => ...], $idempotencyKey)` (from the PHP SDK). Unschedule moves a scheduled campaign
  back to a draft; duplicate copies a campaign into a new draft. Duplicate
  sends the idempotency key you pass, or one it makes up, so a retry returns
  the same copy instead of making a second one.
- The campaign update model takes `name`, `subject`, `from`, `preview_text`,
  `template_id` and `segment_id`: the API now edits these on a draft.
- The email campaign and segment lists take the optional `archived` query
  parameter (`archived=true` lists archived rows).
- The API now answers `422` for a misnamed send time (`send_at`,
  `scheduledAt` on SMS, …) on sends and campaign writes, instead of sending at
  once or dropping it. Use `scheduled_at`.
- Campaign create's `403` now says which refusal it is: `limit_reached` for
  the plan's contact limit, `domain_not_found` / `domain_blocked` /
  `domain_not_verified` for the sender (it was always `domain_not_verified`).
  Read `error.code` to tell them apart.
- Domains: the update model takes `capabilities` (`{ receiving: "enabled" |
  "disabled" }` turns receiving on or off), and domain reads carry
  `capabilities` and a `receiving` object (status, the MX record to publish,
  the last checks).

## 0.4.0

The release this changelog starts from. Earlier changes are in the git history
(tags `sdk-laravel-v*`).
