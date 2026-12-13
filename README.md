# svc-ledger

> **Earlier single-cluster example.** This tenant exercises the [System registry](https://github.com/platform-factory/systems). The [Orders pilot](https://github.com/platform-factory/platform-factory/blob/main/docs/diagrams/management.md) registers workloads by domain.

This example tests adding a second service to the platform. The [tenant file](https://github.com/platform-factory/systems/blob/main/tenants/svc-ledger.yaml) assigns it to the checkout team. The workload runs nginx. There’s no ledger application here.

The [onboarding test](https://github.com/platform-factory/platform-factory/blob/main/docs/build-log/m2-paved-road.md) used a single tenant file after the repository and team group were in place. A later [ownership test](https://github.com/platform-factory/platform-factory/blob/main/docs/build-log/m3-approval-boundary.md) added a [database request](claims.yaml). The workload doesn’t connect to that database.

## Who approves changes here

[ADR-0001](https://github.com/platform-factory/platform-factory/blob/main/docs/adr/0001-repo-boundary-is-approval-boundary.md)
says the owning team approves a service repo.
[`.github/CODEOWNERS`](.github/CODEOWNERS) names `@platform-factory/platform`
instead, on purpose. The owning team is a Google Group, named once, by team,
in this service's tenant file, `systems/tenants/svc-ledger.yaml`
([ADR-0012 §3](https://github.com/platform-factory/platform-factory/blob/main/docs/adr/0012-system-is-the-unit-team-is-a-field.md):
"a second file would be a second binding point"), and CODEOWNERS can name
only GitHub users and teams. A GitHub team per tenant team would be a second
place ownership is recorded, and a team move would have to edit it too.

GitHub requires a pull request here. Approval is optional. The [M3 test](https://github.com/platform-factory/platform-factory/blob/main/docs/build-log/m3-approval-boundary.md) covered external route review in a different repository.

[Platform Factory](https://github.com/platform-factory/platform-factory) · [How it was built](https://github.com/platform-factory/platform-factory/blob/main/docs/archive/README.md#how-this-was-built) · [Apache 2.0](LICENSE) · [Attribution](NOTICE) · [Citation](CITATION.cff)
