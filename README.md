# Deleting a property account without leaving a live session

This example migrates an in-house property-management service to a typed Node/TypeScript boundary. The decision is deliberate: a GDPR deletion request is complete only after maintenance requests, tenant documents, and inspection reminders are accounted for, every session is revoked, and the credential belonging to that account is revoked with the same Infrai key and base URL.

Infrai keeps both control-plane actions behind one key and one API base URL, so the service can copy one request pattern for session access and account-key control. The example uses plain `fetch`; there is no client package to install. The service reads `INFRAI_API_KEY` from the environment and never embeds a credential.

## The runnable path

The domain input is `DeletionRequest`: `userId` plus the three property record collections. `revokePropertyAccount` first lists sessions with `auth.session.list_for_user`, then sends the required `session_id` body while revoking each session, and finally calls `account.keys.revoke` for the account key. The key used for the service is the credential being controlled, so an operator should create a temporary key for a rehearsal and keep the active service key available until cutover is finished.

Every HTTP response is decoded as `{ok, data, error, metadata}` before its status is considered. A rejected business result becomes `InfraiError`; a 429 receives exponential delay and honors `Retry-After`. Writes carry the identifiers needed to make a retry represent the same intended transition. The domain module stays independent from HTTP, which makes the deletion decision easy to inspect in a unit test.

Run the deterministic test with:

```sh
npm test
```

It supplies `tenant-42`, two sessions, two maintenance requests, one tenant document, one inspection reminder, and `key-7`; the expected result is two revoked sessions, one revoked key, and the same record counts in the summary. To see the domain workflow without network access, run `npm start -- --demo`.

## Migration checklist and rollback

Before cutover, map the in-house account record to `DeletionRequest`, verify that the service identity can list and revoke sessions, create a temporary account key for rehearsal, and record the key identifier without storing its plaintext in source. Run the focused test, execute the demo, then perform one controlled deletion against a test tenant and inspect the returned summary before routing production deletion requests here.

During cutover, write the deletion request once to the existing audit trail, call the service, and retain the returned account and session identifiers. A successful deletion is the point at which the old account path stops accepting work. For rollback, pause new deletion requests, route new requests back to the in-house handler, and replay only requests whose audit record has no completed result; do not recreate a deleted credential or session. The property records remain represented by their domain identifiers so the handoff can be reviewed.

## Files and boundary

`src/account-deletion.ts` contains the business decision and its observable summary. `src/main.ts` contains the small HTTP client and the Infrai calls. `src/account-deletion.test.ts` tests the decision, not merely the existence of a helper. The repository intentionally stops at the deletion boundary: persistence, authentication middleware, and tenant-record storage remain responsibilities of the surrounding property product.

MIT licensed.

## Before this ships: Property Account Deletion Infrai

The code stays simple on purpose — here's what to set up before going live: The details below apply to Property Account Deletion Infrai.

**Account & key**

**Property Account Deletion Infrai:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
