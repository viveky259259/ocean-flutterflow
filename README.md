# ocean-flutterflow

An [Ocean](https://github.com/anthropics/ocean) plugin that connects [FlutterFlow Designer](https://designer.flutterflow.io) to your Ocean session via the official FlutterFlow MCP server.

Once installed, Claude in Ocean can read your FlutterFlow project, plan UI changes, and push them through the FlutterFlow MCP — "add a profile screen", "switch the primary color to teal", "wire the login form to Firebase Auth", etc.

## Prerequisites

1. **Ocean** ≥ 0.9.0
2. **Dart SDK** (for the FlutterFlow CLI)
3. **FlutterFlow CLI** with the `ai mcp` subcommand:
   ```bash
   dart pub global activate flutterflow_cli
   ```
4. **FlutterFlow API token** — generate at <https://app.flutterflow.io/account> → *API Tokens*
5. **FlutterFlow project ID** — visible in the project URL on flutterflow.io

## Install

```bash
git clone https://github.com/viveky259259/ocean-flutterflow.git \
  ~/.ocean/plugins/com.flutterflow.designer
```

Then in Ocean:

1. **Settings → Plugins** — confirm "FlutterFlow Designer" appears
2. Open its **Configuration** and fill in:
   - `api_token` — your FlutterFlow API token
   - `project_id` — your FlutterFlow project ID
   - `workspace_dir` — leave as default unless you have a reason to change it
3. **Set the MCP server config** (one-time; Ocean does not yet auto-derive this from plugin config):

   In the plugin's *MCP Server* panel, set:

   | Field   | Value                                                                    |
   | ------- | ------------------------------------------------------------------------ |
   | command | `~/.ocean/plugins/com.flutterflow.designer/bin/flutterflow-mcp`          |
   | args    | *(none)*                                                                 |
   | env     | `FLUTTERFLOW_API_TOKEN=<your token>`                                     |
   |         | `FLUTTERFLOW_PROJECT=<your project id>`                                  |
   |         | `FLUTTERFLOW_WORKSPACE_DIR=~/.ocean/flutterflow-workspace` *(optional)*  |

4. **Activate** the plugin. Ocean spawns `flutterflow ai mcp` over stdio and the FlutterFlow tools become available to Claude.

## Verify

In Ocean's chat, ask Claude something like *"List the screens in my FlutterFlow project."* — it should call a FlutterFlow MCP tool and reply with your screens.

## Troubleshooting

- **`'flutterflow' CLI not found in PATH`** — `pub global activate` puts the binary in `~/.pub-cache/bin`. Add it to your shell PATH.
- **Auth errors** — regenerate the API token at <https://app.flutterflow.io/account>; tokens are scoped per-project.
- **Stale project context** — run `flutterflow ai refresh-workspace --workspace ~/.ocean/flutterflow-workspace` from a terminal.

## Links

- FlutterFlow Designer: <https://designer.flutterflow.io>
- FlutterFlow CLI: <https://pub.dev/packages/flutterflow_cli>
- MCP setup docs: <https://docs.flutterflow.io/flutterflow-cli/build/>
