# Extract structured JSON from web pages via a webhook API using Gaffa

Turn n8n into a small extraction API: other apps POST a batch of URLs and the fields they want, and get structured JSON back from [Gaffa](https://gaffa.dev/?utm_source=n8n&utm_medium=referral&utm_campaign=n8n-nodes-gaffa) on a signed callback.

### Who's it for
Developers and teams who want web data extraction behind one endpoint, without running browsers or writing scrapers.

### How it works
1. **Request**: `POST /extract` with `urls`, `fields` and a `callback_url`, behind header auth. A bad body gets a 400.
2. **Repeat requests**: the same body or `Idempotency-Key` within the window gets the existing `job_id` back, unless its delivery failed.
3. **Job record**: each job is stored in the `extraction_jobs` data table, and the caller gets a 202 with its `job_id`.
4. **Extraction**: each URL goes to Gaffa's `parse_json` through the [Gaffa node](https://www.npmjs.com/package/@gaffa-dev/n8n-nodes-gaffa). Rate limits, timeouts, dropped connections and server errors are retried after a wait, other failures are kept per URL.
5. **Delivery**: the results are saved to the job, signed and posted to `callback_url` with an `X-Signature: sha256=<hex>` header. A failed delivery marks the job and stops with an error.
6. **Status**: `GET /extract-status?job_id=...` returns the job and its results, or a 404.

### Setup
1. Add your Gaffa API key to the Gaffa node.
2. Create a Header Auth credential for both webhooks, callers send that header.
3. Create a Crypto credential with the signing secret you share with the receiver.
4. Publish the workflow. The data table is created on the first request.

### Requirements
- A [Gaffa](https://gaffa.dev/?utm_source=n8n&utm_medium=referral&utm_campaign=n8n-nodes-gaffa) account and API key
- The [Gaffa community node](https://www.npmjs.com/package/@gaffa-dev/n8n-nodes-gaffa)

### Customization tips
- Change the limits, retries and the repeat window in Settings.
- The receiver checks `X-Signature` against HMAC-SHA256 of the raw body with the shared secret.
- Data tables share a storage limit, so delete old jobs now and then. Two identical requests at the same moment can still both run.
