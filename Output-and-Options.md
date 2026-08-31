# Output and Options

## Default output

Without `--json` or `--pretty`, the CLI prints the **response message** from the profile `responses` templates only (not the raw HTTP body).

## JSON output

| Flag | Behavior |
|------|----------|
| `--json` | Compact JSON body |
| `--pretty` | Formatted JSON body |

Example:

```bash
ycallr github get-repo --owner=rust-lang --repo=rust --json
ycallr github get-repo --owner=rust-lang --repo=rust --pretty
```

## Help

```bash
ycallr github create-issue --help
```

Shows command description, endpoint, method, parameters, and body hints from the compiled profile.

## Response templates

Message templates support `{input.*}` and `{output.*}` placeholders. See the [ycallr-core API Profiles](https://github.com/Coditary/ycallr-core/wiki/API-Profiles) page.
