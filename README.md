# Canada Government Engine (CGE)

An independent, public civic-technology and government-infrastructure monorepo for Canada.

**This is not an official Government of Canada, provincial, territorial, municipal, or agency website or service. It is not endorsed by any government.**

## Scope
CGE is organized around the federal jurisdiction, all 10 provinces and 3 territories, and shared engines and integrations. The Ageless Government Engine (AGE) is shared infrastructure, not a jurisdiction.

## Current status
The public destination repository is established. This initial foundation is proposed through a pull request. The source manifest is an inventory, not an import authorization. No upstream repositories or datasets have been imported.

Start with [Governance](GOVERNANCE.md), [Security](SECURITY.md), [Contributing](CONTRIBUTING.md), [Notice](NOTICE), the [assembly plan](docs/engines/monorepo-assembly/canada-government-engine.md), and the [candidate source manifest](config/monorepo-manifests/canada-government-engine.yml).

## Structure
```text
federal/
provinces-territories/{alberta,british-columbia,manitoba,new-brunswick,newfoundland-and-labrador,northwest-territories,nova-scotia,nunavut,ontario,prince-edward-island,quebec,saskatchewan,yukon}/
shared-engines/ageless-government-engine/
sources/ schemas/ integrations/ docs/ tests/ scripts/ .github/workflows/
```

## Safeguards
Every repository and dataset requires an individual relevance, maintenance, provenance, licensing, privacy, security, sensitivity, and terms review. Organization inventories are discovery inputs only. Software licenses do not automatically cover datasets, documentation, media, or API content. Personal, confidential, restricted, classified, and operationally sensitive information is excluded unless a lawful, explicit basis and safeguards are established.

The initial planner is read-only and blocks execution. A manifest entry is never sufficient authorization to import.

## Validation
Install dependencies from `requirements.txt`, then run:
```sh
python scripts/validate-monorepo-manifest.py --manifest config/monorepo-manifests/canada-government-engine.yml --schema schemas/monorepo-manifest.schema.json
python scripts/plan_monorepo_assembly.py --manifest config/monorepo-manifests/canada-government-engine.yml --schema schemas/monorepo-manifest.schema.json
PYTHONPATH=scripts python -m unittest discover -s tests -p 'test_validate_monorepo_manifest.py' -v
```
The planner does not clone, import, create branches, or write to GitHub.

## Licensing
No blanket license is asserted for third-party material. A license for original CGE code and documentation will be selected before substantive original contributions are published. Imported sources retain their own terms; see [NOTICE](NOTICE).
