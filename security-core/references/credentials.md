# Credentials and Sensitive Configuration

Read for a new credential consumer or destination, secret-value access, permission changes,
or suspected exposure. Routine use of an already authorized client does not trigger a new approval.

## Choose the Operation

| Operation | Procedure |
| --- | --- |
| Inspect names, structure, placeholders, or sanitized settings | Use targeted redacted inspection. Do not display the full file to discover whether it contains a secret. |
| Use an existing credential through an approved client | Keep the current resource scope and let the runtime resolve the value; do not retrieve the value into agent context. |
| Bind a credential to a new process or endpoint | Verify purpose, consumer, destination, duration, and minimal permissions. Obtain scoped authorization if this exposure is not already covered. |
| Read, export, rotate, revoke, or expand a credential | Follow the authorized sensitive-change procedure and runtime gates. Approval to use a service is not permission to reveal its credentials. |

## Configuration Cues

These are inspection/redaction cues, not automatic CRITICAL classifications or proof of a secret.
Inspect only configuration relevant to the task, not the user's entire home or credential inventory.

| Ecosystem | Common locations |
| --- | --- |
| Python | `pip.conf`, `.pypirc` |
| JavaScript | `.npmrc`, `.yarnrc`, `.yarnrc.yml`, `bunfig.toml` |
| .NET | `NuGet.Config`, `nuget.config` |
| Rust | `.cargo/credentials`, `.cargo/credentials.toml` |
| JVM | Maven `settings.xml`, `gradle.properties`, `credentials.sbt` |
| PHP, Ruby, Lua, R | Composer `auth.json`, `.bundle/config`, `.luarocks/config*`, `.Renviron` |
| Git | `.git-credentials`, `.netrc`, credential-helper configuration |
| Containers and Helm | `.docker/config.json`, containers `auth.json`, Helm repository configuration |
| Kubernetes | kubeconfig, `.kube/config`, service-account credentials |
| Terraform/OpenTofu | state, saved plans, `*.tfvars*`, `*.tfbackend`, CLI credential settings |
| Ansible | inventories, group/host variables, vault files |
| General | `.env*`, application secret configuration, secret-store output |

An `.env.example` with placeholders does not need secret-access approval. A public configuration
file can still select an unsafe endpoint or executable helper: review the changed behavior.

## Runtime Delivery

- Use an existing approved secret store, credential helper, workload identity, or ephemeral injection.
- Bind only the required secret to the named process and destination, with minimal permissions and lifetime.
- A private registry fetch may use a scoped read-only registry token. Do not forward the agent's entire environment, home, cloud credentials, or package-manager configuration.
- Keep authentication in the designated client. Do not put secret values in prompts, command arguments, debug traces, reports, image layers, URLs, or copied artifacts.
- Keep build hooks, plugins, and untrusted project code outside the credential-bearing fetch process whenever possible.
- If execution needs that credential, assess the specific code and exposure in the approved sandbox; do not relabel execution as data-only fetch.
- Do not invent a broker or deploy new infrastructure when an approved mechanism already exists.

## Exposure

Stop further disclosure, report the affected credential or resource without its value, preserve useful
evidence, and initiate authorized revocation/rotation. Removing a secret from the latest commit or
log output does not invalidate already exposed credentials. Do not destroy evidence while cleaning up.
