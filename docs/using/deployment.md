# Deployment

How to get `skyflow-ai-data-control` running on Kong. Pick the path that matches how
you run Kong, then configure the plugin ([operations.md](operations.md)) and
validate.

The plugin ships as two files — `schema.lua` and `handler.lua` — under
[`plugin/kong/plugins/skyflow-ai-data-control/`](../../plugin/kong/plugins/skyflow-ai-data-control).
There are no databases, migrations, or extra modules.

## Choose your path

| You run Kong as… | Use |
| --- | --- |
| **Any Konnect-managed data plane** — hybrid (you run the container) or Dedicated Cloud Gateway (Konnect runs it) | **Path A — streamed custom plugin.** Recommended. No image change. |
| **Self-managed Kong with no Konnect control plane** (OSS / Enterprise, db-less or DB-backed) | **Path B — local install** (rock or mounted files) |
| **Konnect Serverless** (free shared gateway) | Not supported — Serverless does not run custom plugins. Use a hybrid data plane for a free option. |

Do not mix the two paths on one data plane. A node that lists
`skyflow-ai-data-control` in `KONG_PLUGINS` expects the code locally and will not
wait for the stream; a control plane that already has a schema registered through
the older `plugin-schemas` endpoint conflicts with a streamed upload of the same
name.

## Path A — Streamed custom plugin (Konnect)

The plugin is uploaded to the control plane and streamed to every data plane over
the existing cluster connection. The data-plane image stays stock.

1. **Set four data-plane variables and restart** —
   `KONG_CUSTOM_PLUGIN_STREAMING_ENABLED=on`, `KONG_UNTRUSTED_LUA=lax`,
   `KONG_PLUGINS=bundled`, `KONG_VAULTS=bundled`. Why each one is needed:
   [`deploy/streaming/data-plane-env.md`](../../deploy/streaming/data-plane-env.md).
2. **Build the upload payload** with `make bundle`. Konnect caps the handler at
   102,400 bytes and the source handler is over it; the bundle strips comments
   and re-runs the offline suite against the stripped copy. It writes
   `upload/handler.lua` + `upload/schema.lua` (for the UI) and
   `custom-plugin.json` (for the API).
3. **Upload** — Gateway Manager → Plugins → *New plugin* → *Create custom plugin*
   → **Streamed custom plugin**, named exactly `skyflow-ai-data-control`, with the
   files from `upload/` (schema in the schema slot, handler in the handler slot).
   Or `POST custom-plugin.json` to
   `/v2/control-planes/{cp}/core-entities/custom-plugins`. For later upgrades use
   [`scripts/deploy-streamed-plugin.sh`](../../scripts/deploy-streamed-plugin.sh),
   which orders the schema upload and instance fix-ups safely.
4. **Sync config** — services, routes and plugin config live in
   [`deploy/streaming/kong.yaml`](../../deploy/streaming/kong.yaml):

   ```bash
   cd deploy/streaming
   export DECK_KONNECT_TOKEN=kpat_... DECK_KONNECT_ADDR=https://us.api.konghq.com
   deck gateway sync kong.yaml --konnect-control-plane-name <your-cp>
   ```

## Path B — Local install (self-managed Kong without Konnect)

Put the two files on the node's Lua path and enable the plugin by name:

```bash
# from a rock
luarocks make ./plugin/kong/plugins/skyflow-ai-data-control/skyflow-ai-data-control-0.7.0-1.rockspec

# or mount the source tree, as the offline harness does
#   volumes:   ./plugin:/kong-plugins:ro
#   KONG_LUA_PACKAGE_PATH=/kong-plugins/?.lua;;

KONG_PLUGINS=bundled,skyflow-ai-data-control
```

The code is not sandboxed on this path, so `KONG_UNTRUSTED_LUA` and the 102,400-byte
cap do not apply. [`test/offline-harness/`](../../test/offline-harness) is a working
example (db-less Kong + mock Skyflow + mock LLM) and the quickest way to try the
plugin with no accounts or keys.

## Configure the plugin

Attach `skyflow-ai-data-control` to a Route/Service with your Skyflow vault details.
See [operations.md](operations.md) for ready-to-copy decK, Admin API, KIC, and
Konnect config, including the nested-proxy layout for composing with `ai-proxy`.

Choose an auth method. `credentials.method` defaults to **`sts`**, the only one
where the gateway holds no Skyflow credential at all: the caller's enterprise IdP
token is exchanged (RFC 8693) for a short-lived Skyflow bearer whose `ctx` is
their signed claims. Configure `credentials.sts.service_account_id`,
`expected_issuer` and `expected_audience`; none of those is a secret, so nothing
on the data plane is worth stealing.

The other two methods do put a credential on the gateway, and should be supplied
as a secret reference (`{vault://env/...}`, HashiCorp Vault, AWS/GCP Secrets
Manager, or a Konnect control-plane secret) rather than inline:
`jwt_credential.service_account_json` (an RSA private key) or
`bearer_token.api_key`. See [security.md](security.md).

## Validate

Start in observe mode, then enforce:

```bash
# de-identify only: the provider should receive tokens; the client gets a normal answer
curl -i https://<your-gateway-host>/v1/chat/completions \
  -H "Authorization: Bearer $IDP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Email Jane Doe at jane@acme.com"}]}'
```

Under the default `sts` method the caller's IdP token is required — without it the
request is refused, which is itself a useful check that the plugin is in the path.
Confirm the upstream/provider received `[NAME_…]` / `[EMAIL_ADDRESS_…]` instead of
the real values. Set `dry_run: true` first to log detections without altering
traffic, then flip to enforcing — see the rollout playbook in
[operations.md](operations.md#rollout-playbook).
