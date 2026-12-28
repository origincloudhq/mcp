# Contributing

Thank you for helping improve Origin Cloud's MCP tools.

## Issues

Open an issue for anything that is wrong, unclear or missing: a tool that
behaves differently from its description, an input schema an agent can't
fill in, a description that doesn't explain enough. Say which tool it is
about, and include the call and its result where you can, with tokens and
account details removed.

To report a security vulnerability, don't open an issue: use **Report a
vulnerability** on this repository's Security tab, which reaches us
privately.

## Pull requests

Pull requests are reviewed and merged here. For anything larger than a small
fix, open an issue first, so that we can agree on the change before you spend
time on it. CI must pass: the checks below, run on every pull request.

## How the tools are built

- `crates/mcp` is the library, `origincloud-mcp`. `src/server.rs` is the MCP
  server of a session: the tools it exposes and the SDK clients their calls
  go through. `src/arguments.rs` checks a call's arguments against the tool's
  input schema, and `src/runtime.rs` holds what the generated tools share:
  decoding the request, answering, and waiting on operations.
- `crates/mcp/src/generated/` is generated from the API definitions in
  [origincloudhq/api](https://github.com/origincloudhq/api), at the commit
  `API_REVISION` names, by this repository's generator, `generator/`.

The generator downloads the API's dependencies from the Buf Schema Registry
at the commits its `buf.lock` pins, checks them against the digests it pins,
and compiles the definitions with [protox](https://docs.rs/protox). For each
service, the packages `origincloud.{service}.{version}`, it writes
`{service}.rs`, a tool per method of the newest version's services:

- its input schema, the request message in proto3 JSON, without
  output-only fields, the resource's name in a create, and the immutable
  fields of the resource an update carries, its `google.api.field_behavior`
  annotations deciding which fields are required;
- its description, from the definitions' comments;
- its hints, from the method: read-only for a GET binding, destructive for a
  delete, idempotent for a read or a request with a `request_id`;
- the code that decodes the arguments into the SDK's request and calls the
  SDK's client, and, for a method answering with a `google.api.HttpBody`,
  a file rather than JSON, answers with the file, which the server hands
  the agent as an embedded resource, its bytes in base64, named by the URL
  of the call. That URL's path is built by the SDK client's own check of
  its path fields, so a full resource name in `name` names the file by its
  relative name, as the call sends it (`generator/src/resources.rs` gives
  each field the services the SDK's generator gives it).

The operation methods, `origincloud.longrunning`'s `GetOperation` and
`WaitOperation`, are tools of each service whose methods answer with
long-running operations (`pvs_wait_operation`), because every service serves
the operations its methods return at its own host. The generator also writes
`tools.rs`, every service's tools and the dispatch to them, and the
descriptors of every package it read, `api.binpb`, from which the tests check
that every method has a tool and that the hints follow the methods.
`generator/src/tools.rs` implements the scheme.

The server's instructions describe the tools, then give the rules every
Origin Cloud agent skill shares: `shared/rules.md` of
[origincloudhq/skills](https://github.com/origincloudhq/skills), at the
commit `SKILLS_REVISION` names, which `scripts/generate.sh` copies to
`crates/mcp/src/generated/rules.md`. The rules are changed there, never
here; `scripts/update.sh` moves `SKILLS_REVISION` to the head of that
repository when they change.

What the API definitions don't express is in `generator/tools.toml`, by
service, method and request field (`pvs`, `UpdateVolume`, `volume.size_gib`):

- `[[no_tool]]` leaves a method without a tool, with the reason. The coverage
  test fails for any method of the API that has neither a tool nor an entry
  here, which is what keeps the tools at parity with the API;
- `[[exclude]]` leaves a field out of a method's input schema, when the
  method doesn't take it although its request message has it, with the
  reason;
- `[[require]]` makes a field required in a method's input schema, when
  its `google.api.field_behavior` doesn't, with the reason, which the
  tool's description gives;
- `[[one_way]]` marks a change that can't be undone, with its consequence:
  the method's tool is destructive, and its description says what can't be
  undone. Without a `field` the entry marks the whole method, for one that
  is one-way as a call and isn't a delete (`DestroySecretVersion`);

- `[[sensitive]]` marks a read whose answer is secret material that then sits
  in the model's context (`secretmanager`'s `AccessSecretVersion`, a secret's
  plaintext, or a boot log in `compute`'s `GetInstanceSerialOutput`), with the
  reason: the tool's description says so, a client sees
  it as not read-only so that it asks before a call, and a session offers it
  only when `Options::allow_sensitive` is set, never a read-only one.

- `[[guest_output]]` names the `bytes` field of a read's response that a
  guest wrote (`compute`'s `GetInstanceSerialOutput`): the tool's description
  and its answer mark it as untrusted content, and the answer gives it as
  escaped text rather than base64, cut at 256 KiB, without retrying a refused
  call. Give every method answering with a guest's
  bytes such an entry.

`[[one_way]]` is the one list of the API's changes that can't be undone,
for every client that asks before one, not only the tools: the
[`origin` CLI](https://github.com/origincloudhq/cli)'s generator reads it at
the commit the CLI depends on, and a command setting such a field (or, for an entry
without one, a command for the method) requires
`--yes`, refusing without it with the entry's `verb` ("refusing to grow
volume …") and its consequence; the
[agent skills](https://github.com/origincloudhq/skills) read it at the
commit they pin, and tell the agent to ask before the change. Neither keeps
a copy, so a one-way change is added here, with its `verb`, and reaches
them as they move to the commit that has it.

The generator warns when an entry names a service, a method or a field the
API doesn't have, and the coverage test fails for a `[[no_tool]]` entry
naming no method, so that an entry can't silently stop applying; regenerate
after changing the table.

Everything the generator runs is pinned by `Cargo.lock`, so generating from
the same API always gives the same code. The tools use the SDK's request and
response types, so the SDK commit `Cargo.toml` pins must have been generated
from the same API revision; the scripts check that.

So a change to what a tool offers starts in the API, and reaches the tools
through the SDK; a change to how every tool behaves is a change to the
generator or the library. Never edit the generated files.

The regeneration workflow (`.github/workflows/regenerate.yml`) moves the
tools to the newest SDK, and the API revision it was generated from, when the
SDK releases, and daily, and opens a pull request when that changes
anything. Once its CI passes, `merge-regeneration.yml` merges it, unless
someone added commits to it, which then wait for review, and
`downstream.yml` moves the CLI to it. The merge and the dispatch use a
GitHub App's token (the variable `REGENERATE_APP_ID` and the secret
`REGENERATE_APP_PRIVATE_KEY`); without it, the pull request is merged by
hand. If the API gained a
method the generator can't make a tool for, the generator says so on
standard error and the coverage test fails: extend the generator on that
pull request, or list the method under `[[no_tool]]` with the reason.

### A new service

When the API gains a service, regeneration writes its tools, and
`scripts/update.sh` adds the service's SDK crate, `origincloud-{service}`
from `origincloudhq/sdk-rust` at the same `rev` as the others, to
`[workspace.dependencies]` in `Cargo.toml` and to `crates/mcp/Cargo.toml`,
and keeps it at the SDK's head from then on.

The regeneration pull request names the service, and `merge-regeneration.yml`
leaves it for review rather than merging it: a new service is a set of tools
no one has looked at yet. Review them on that pull request, and give a method
an agent shouldn't be handed a `[[no_tool]]` entry with the reason, as
`iam`'s `CreateServiceAccount` has. A service whose every method has one, as
`sts` has, is no toolset, and the tools call no SDK crate of it: take its
crate out of both `Cargo.toml`s again.

Nothing else names a service: the scripts, the generator and the tests find
every service in the API. A file under `origincloud/` whose package isn't
shaped `origincloud.{service}.{version}` fails generation, rather than being
left out unnoticed.

## Checks

Rust (the version `rust-toolchain.toml` names), git and network access are all
you need.

```sh
scripts/generate.sh            # generate the tools of every service again
scripts/generate.sh --check    # check the checked-in tools are what the API generates
scripts/update.sh              # move to the newest SDK and its API revision, and generate
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

CI also checks the scripts with shellcheck.

## License

By contributing, you agree that your contribution is licensed under the
Apache License 2.0, like the rest of this repository.
