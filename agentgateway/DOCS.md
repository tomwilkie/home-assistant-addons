# agentgateway

Runs [agentgateway](https://github.com/agentgateway/agentgateway), a proxy
that puts your LLM providers, Model Context Protocol (MCP) servers and agents
behind one address.

## First start

1. Start the add-on and click **Open Web UI**.
2. Add a model or an MCP server.
3. Require an API key, as described in
   [Require an API key](#require-an-api-key).

Clients on your network connect to port `4000`: LLM clients at
`http://homeassistant.local:4000/v1`, and MCP clients at
`http://homeassistant.local:4000/mcp`. Until you add a model or a server, the
port answers every request with an error.

## Options

- `log_level`: how much agentgateway logs, one of `trace`, `debug`, `info`,
  `warn` or `error`.
- `env_vars`: environment variables, each with a `name` and a `value`. Use them
  to keep API keys out of the configuration file.

## API keys and other secrets

The configuration file can refer to an environment variable as `$NAME`. To give
a model its provider's API key:

1. Add the key to Home Assistant's `secrets.yaml`:

   ```yaml
   openai_api_key: YOUR_API_KEY
   ```

2. Set the variable in the add-on's `env_vars` option:

   ```yaml
   env_vars:
     - name: OPENAI_API_KEY
       value: "!secret openai_api_key"
   ```

3. Restart the add-on.
4. In the model's settings, enter `$OPENAI_API_KEY` as the API key.

If the configuration file refers to a variable that isn't set, agentgateway
doesn't start.

## Require an API key

By default, anybody who can reach port `4000` can use your models and MCP
servers. The following configuration makes clients send a key, which this
example reads from a variable called `GATEWAY_KEY`:

```yaml
llm:
  policies:
    apiKey:
      mode: strict
      keys:
      - key: $GATEWAY_KEY
mcp:
  policies:
    apiKey:
      mode: strict
      keys:
      - key: $GATEWAY_KEY
```

Add each `policies` block to the `llm` or `mcp` section that you already have.
Clients send the key as `Authorization: Bearer YOUR_KEY`.

To close the port to your network, clear it in the add-on's **Network**
settings. Other add-ons can still reach it at the add-on's hostname.

## Configuration file

The configuration is in `config.yaml` in the add-on's configuration folder,
`/addon_configs/<id>_agentgateway/` (mounted at `/config` in the container). The
UI edits the same file. agentgateway reloads the file when it changes. The
[configuration reference](https://agentgateway.dev/docs/standalone/latest/reference/configuration/)
describes every setting.

The add-on writes the file only when it doesn't exist. If you write your own,
keep these parts of the default, which put the UI in Home Assistant:

```yaml
gateways:
  ingress:
    port: 8099
ui:
  gateways: ingress
  basePath: $INGRESS_PATH
  policies:
    authorization:
      rules:
      - allow: source.address == "172.30.32.2"
```

The UI has no login of its own. The rule accepts requests from Home Assistant
only, which checks that you are signed in as an administrator. Without the
rule, other add-ons can change your configuration.

To start again from the default, delete `config.yaml` and restart the add-on.

## Data

The request log is a database in the add-on's private data folder. Home
Assistant backs up the database and the configuration folder. Any key that you
write in `config.yaml` instead of in `env_vars` is in those backups too.

## Limits

- The add-on can't run MCP servers that start with a command, such as `npx` or
  `uvx`, because the image doesn't contain those tools. Run the server
  elsewhere and connect to it over HTTP.
- The playgrounds and **Client Setup** expect port `4000` at the address in
  your browser. If you open Home Assistant at another address, such as through
  a tunnel, set `ui.clientSetup.llm.baseUrl` and `ui.clientSetup.mcp.baseUrl`.

## Versions

The add-on version is the upstream release, such as `1.9.0`. See the
[releases](https://github.com/agentgateway/agentgateway/releases).
