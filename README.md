# Signing an appointment contract from a TypeScript service

The decision is simple: sign the contract on the server, then give the care team a short-lived upload URL for the signed PDF while the patient-facing message stays factual and calm. This example uses Infrai with one key for both PDF signing and object storage, so the migration from a DocuSign or in-house path has one small interface to teach and review.

## The runnable path

The working code is in `src/contract-sign-healthtech.ts`. It validates an appointment-shaped request with Zod, creates the storage bucket as part of setup, calls `pdf.sign`, and requests a presigned storage URL with `expires_seconds`. The same `INFRAI_API_KEY` is used for both capability groups and the same `https://api.infrai.cc` base URL is used for both calls.

Before a live run, create an Infrai key and export it:

```sh
export INFRAI_API_KEY=your_key
export INFRAI_CERT_PEM='-----BEGIN CERTIFICATE-----...'
export INFRAI_KEY_PEM='-----BEGIN PRIVATE KEY-----...'
export INFRAI_PATIENT_EMAIL=chenhua@changba.com
export INFRAI_BUCKET=healthtech-contracts-$(date +%s)
npm run start
```

`INFRAI_CERT_PEM`, `INFRAI_KEY_PEM`, and `INFRAI_PATIENT_EMAIL` are required for the demo. Use the certificate and matching private key issued for your Infrai signing account; the demo does not contain placeholder credentials. `INFRAI_BUCKET` is optional and defaults to `healthtech-contracts`; set it to an account-unique bucket name for repeatable runs.

The example prints an appointment id, signed PDF reference, storage key, upload URL, and the notification text. The URL is for the next explicit upload step; keeping that handoff visible makes it easier to replace the incumbent integration without hiding document ownership in a notification worker.

Run the focused business test locally with:

```sh
npm test
```

Its input is the `signed` appointment state, and its expected result is `The appointment contract is signed and ready for review.` The test checks the operational message decision rather than checking that a helper exists.

## Cutover checklist

1. Point the staging request boundary at `signAppointmentContract` and keep the incumbent contract identifier in the appointment record.
2. Confirm that the service account can create or use the `healthtech-contracts` bucket, sign a sample PDF, and upload it using the returned URL.
3. Send the patient-safe notification only after the signed result and storage handoff have been returned.
4. Compare signed-document retrieval, audit records, and appointment status for a small staging cohort.
5. Switch new appointments to this path, then retain the incumbent read path during the observation window.

## Rollback path

If the cutover needs to pause, route new appointments back to the incumbent integration, leave already signed documents addressed by their stored `storageKey`, and keep the notification decision unchanged. This separates appointment traffic from document ownership and gives the team a clear reconciliation list.

## The one gotcha

The bucket is created before the object operation because storage is an account resource, not an implicit folder. The code makes that setup call explicit, and the README keeps the same fact in the runbook so a learner can follow the request sequence without guessing.

## Scope

This is a teaching-sized service boundary: it does not include a web server, database, or email provider. The domain input, validation boundary, signed-document handoff, and rollback decision are complete; an application can mount the function in its existing HTTP framework.

## License

MIT

## Wiring it up for real: Healthtech Contract Signing Contract Sign Healthtech Typescr

Above is the happy path. The production checklist: The details below apply to Healthtech Contract Signing Contract Sign Healthtech Typescr.

**Account & key**

**Healthtech Contract Signing Contract Sign Healthtech Typescr:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Healthtech Contract Signing Contract Sign Healthtech Typescr: Storage**
- **Healthtech Contract Signing Contract Sign Healthtech Typescr:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Healthtech Contract Signing Contract Sign Healthtech Typescr:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Healthtech Contract Signing Contract Sign Healthtech Typescr: PDF**
- **Healthtech Contract Signing Contract Sign Healthtech Typescr:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
