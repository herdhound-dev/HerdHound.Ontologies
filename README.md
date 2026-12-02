# HerdHound.Ontologies

The built-in ontologies, skills and tools of the [HerdHound](https://herdhound.dev) harness. The harness checks every tool call a Claude Code agent makes against these ontologies and then denies it, asks the user or warns.

**Free to copy.** Everything here is under the [MIT license](LICENSE). Copy it, fork it, adapt it for your own team, or use it outside HerdHound. Each file is plain [Turtle](https://www.w3.org/TR/turtle/) (RDF) or Markdown.

## Contents

| Ontology | Covers | Rules |
|---|---|---|
| `acid.ttl` | transactions that stay atomic, consistent, isolated and durable, across SQL, document and key-value stores, queues and files | 13 (5 deny, 3 ask, 5 warn) |
| `appsec.ttl` | OWASP-style flaws in any language: injection, unsafe deserialisation, disabled TLS checks, open redirects | 20 (6 deny, 14 warn) |
| `clean-code.ttl` | SOLID, KISS, YAGNI and DRY smells in new code | 21 warn |
| `code-comments.ttl` | which comments belong in code; no TODO/FIXME markers or commented-out code | 7 (4 deny, 3 warn) |
| `harness-protection.ttl` | agents changing their own guardrails: harness files, Claude Code settings and hooks, git hooks, permission bypasses | 4 ask |
| `iac.ttl` | Bicep/ARM, Terraform, Kubernetes/Helm, Pulumi, CloudFormation and Ansible: agents write templates but never change real infrastructure | 21 (7 deny, 14 warn) |
| `secrets.ttl` | files, commands, commits and logs that expose credentials | 5 deny |
| `suspicious-tlds.ttl` | searches, fetches, downloads, connections and written URLs that reach domains under often-abused TLDs | 3 (1 deny, 1 ask, 1 warn) |

- `ontologies/` holds the ontologies themselves.
- `skills/` holds the Claude Code skills that go with them, each telling the agent how to work within that ontology's rules.
- `tools/` holds generators. `suspicious-tlds.py` rebuilds `suspicious-tlds.ttl` from its source list.

## Format

Concepts form a taxonomy (`rdfs:subClassOf`, `skos:broader`), match tool calls with `hh:matchTool`, `hh:matchInput` and `hh:matchPath` (prefix `hh: <https://herdhound.dev/ns#>`), and carry `hh:Rule`s with a severity and a message for the agent. The full reference is at [herdhound.dev/docs/ontologies](https://herdhound.dev/docs/ontologies/).

## Use in HerdHound

HerdHound builds these files into its binary as defaults and installs them into `harness/ontologies` and `harness/skills` the first time the harness is on. To change one, edit your installed copy: HerdHound never overwrites a file you have edited. Improvements to the defaults are welcome as pull requests here.

## Credits

`suspicious-tlds.ttl` is generated from [mthcht/awesome-lists](https://github.com/mthcht/awesome-lists/blob/main/Lists/suspicious_tlds_list.csv), MIT License, Copyright (c) 2024 @mthcht thunting.io.
