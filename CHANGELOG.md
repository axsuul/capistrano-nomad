## [Unreleased]

## [0.16.5]

- Plan jobs in their registered namespace so `upload_plan` previews a namespaced job against itself instead of a same-named job in the default namespace

## [0.16.4]

- Request raw JSON when inspecting periodic jobs so the force task reads the deployed periodic configuration

## [0.16.3]

- Add a generated `:force` task to launch a periodic child through the configured manager host and Nomad token
- Reject non-periodic and disabled periodic jobs before submitting a force request
- Fail the Capistrano command when job inspection or periodic force fails

## [0.16.2]

- Fail `upload_plan` and other plan operations when Nomad rejects a job or cannot determine the plan
- Keep successful plans with allocation changes successful despite Nomad's exit code 1
- Include CLI regression tests in the gem

## [0.16.1]

- Pass every configured variable file to `nomad plan` and `nomad run`

## [0.16.0]

- Add `:redeploy` task that stops job before performing a full deploy to ensure fresh allocations
- Add `:agent_info` task for efficient command execution in containers via SSH + Nomad exec

## [0.15.1]

- Fix console task to preserve TTY interactivity by using eval instead of piping into /bin/sh

## [0.15.0]

- Fix command escaping for console task to support complex commands with special characters using base64 encoding

## [0.14.1]

- Support for `IS_DETACHED` environment variable to run jobs in detached mode (e.g. `IS_DETACHED=true cap production nomad:app:deploy`)

## [0.14.0]

- `nomad:deploy` properly deploys all jobs across all namespaces now

## [0.13.3]

- Support for namespace-level `erb_vars` that are passed to all jobs within that namespace

## [0.13.2]

- Add missing start job task

## [0.13.1]

- Support for starting jobs (e.g. `cap production nomad:app:start`)

## [0.13.0]

- Support for `NOMAD_TOKEN` environment variable authentication via `:nomad_token` configuration option

## [0.1.0] - 2023-09-09

- Initial release
