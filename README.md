# svc-ledger

The second tenant of the Platform Factory reference build, and a placeholder:
it exists so that C-05 ("onboard a second tenant with one file") has a real
service repo to point at, owned by a different team (`checkout`) than
`svc-hello` (`payments`). The workload is a stock unprivileged nginx pulled
through the platform's Docker Hub remote (ADR-0010); there is no application
code. `claims.yaml` asks for one database, added 2026-11-03 as C-24's fixture;
nothing here connects to it.

What C-05 measures is on the platform side: one `System` file in the
`systems` repo produces this service's namespace, quota, RBAC, Argo CD
project and Application, Google service account and registry — and this
`k8s/` directory is what that Application syncs, which is how "usable
namespace" is checked (a Deployment admitted under the tenant's AppProject).

## Who approves changes here

[ADR-0001](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/adr/0001-repo-boundary-is-approval-boundary.md)
says the owning team approves a service repo.
[`.github/CODEOWNERS`](.github/CODEOWNERS) names `@platform-factory/platform`
instead, on purpose. The owning team is a Google Group, named once, by team,
in this service's tenant file, `systems/tenants/svc-ledger.yaml`
([ADR-0012 §3](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/adr/0012-system-is-the-unit-team-is-a-field.md):
"a second file would be a second binding point"), and CODEOWNERS can name
only GitHub users and teams. A GitHub team per tenant team would be a second
place ownership is recorded, and a team move would have to edit it too.

Nothing is enforced either way. This repo's ruleset requires no approval
(read on 2026-11-28), because GitHub does not let a pull request's author
approve it and one person authors every pull request here
([M1 log, surprise 2](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/build-log/m1-spine.md)).

M3 closed on 2026-11-03 and did not change that. Its approval claim, C-09
([glossary](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/GLOSSARY.md)),
was about security's review of a route moved into `edge-config`'s
`external/` folder, not about a team approving its own repo. Every path
into that folder that went through the ruleset's required-reviewer rule was
blocked; the one change that reached it went in while the owner lifted that
rule for ten seconds, which the log records as slipped (not scored). C-09 was
graded ADJUSTED, its ceiling, because the rule moved from
CODEOWNERS into a ruleset's required reviewer (ADR-0021 §10). One person is
the author and the only member of `security`, so the run shows that GitHub
enforces a path-scoped rule, not that duties are separated
([M3 build log](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/build-log/m3-approval-boundary.md),
"Claims graded"). None of M3's claims tested how a team's own approval of a
service repo gets enforced.

Part of the Platform Factory reference implementation; the design seed lives
at https://github.com/platform-factory/platform-factory-concept.

Platform Factory was designed and written by **Ronak Patel**
([thecloudgeek LLC](https://github.com/thecloudgeek)). Licensed Apache-2.0 —
the attribution to keep is in [NOTICE](NOTICE), and
[CITATION.cff](CITATION.cff) says how to cite it.
