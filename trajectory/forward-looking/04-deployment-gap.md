# versioning & branching & CI

And just like that, both Strata repositories have their engineering environments ready on Christmas Eve. 💀🤣

What you're describing is the next stage of Strata's engineering maturity: **transitioning from building a system to maintaining an operational system while continuing its development.**

Until now, Strata has essentially been a pre-production engineering project. Once Phase 1 is deployed, system stability becomes an ongoing obligation rather than a milestone.

I would organize your future deployment literature into four areas.

## **1. Versioning and release management**

The versions in `package.json` and `pyproject.toml` are currently independent package versions. Neither automatically represents the version of the entire Strata platform.

You should eventually study Semantic Versioning (SemVer):

![alt text](image.png)

An illustrative release history for Strata could be:

| Version | Milestone                                 |
| ------- | ----------------------------------------- |
| `0.x.x` | Pre-production development                |
| `1.0.0` | Initial operational release               |
| `1.0.1` | Production defect correction              |
| `1.1.0` | New backward-compatible functionality     |
| `2.0.0` | Breaking changes to established contracts |

One important distinction: **Phase 2 does not necessarily mean version 2.0.0.** Business development phases and software compatibility versions serve different purposes.

You will also need to consider Git tags, release notes and version compatibility between the configuration and forecast systems.

## **2. Branching strategy and protection**

Your instinct is correct. Once Phase 1 is deployed, I would stop committing directly to `main`.

However, I wouldn't introduce an elaborate GitFlow architecture with permanent development branches unless there is a demonstrated need.

A simple protected-main workflow would likely serve you well.

![alt text](image-1.png)

Production itself should run a specific released version or commit, rather than automatically depending on whatever happens to be on `main`.

That separation allows you to continue developing without inadvertently changing the deployed system.

## **3. Continuous integration (CI)**

This is where your investment in automated testing starts paying dividends beyond local development.

You already have 522 backend tests and 498 frontend tests in the configuration system. GitHub Actions can turn those into automated merge requirements.

![alt text](image-2.png)

Your engineering policy of defining behavioral contracts, designing tests and deliberately verifying that consequential regression tests detect defects becomes even more valuable here.

You are effectively converting your engineering policies into mechanically enforced repository policies.

## **4. Continuous delivery and production operations**

This is a separate discipline from CI. Passing all tests establishes eligibility for deployment, not necessarily permission to deploy.

Eventually, you should study:

- Build artifacts and reproducible releases.
- Development, staging and production environments.
- Secrets and environment-specific configuration.
- Database migrations and backup strategies.
- Deployment approval and rollback mechanisms.
- Production logging, monitoring and health checks.

Especially with Strata's upcoming SQLite-to-PostgreSQL migration, rolling back application code and rolling back database state are two very different problems.

## **When should you study these?**

Given your low-breadth, high-depth approach, I would sequence the immediate work as follows:

| Stage             | Focus                                            |
| ----------------- | ------------------------------------------------ |
| Now               | Forecast engine integration                      |
| After integration | End-to-end system validation                     |
| Before production | Versioning, branch protection and CI             |
| Cloud migration   | Deployment infrastructure and operational safety |
| After launch      | Incremental improvements to release automation   |

You don't need to implement a sophisticated CI/CD pipeline today. Although I would establish basic CI and branch protection **before** Phase 1 goes live, rather than afterward.

What I find particularly interesting about your progression is how naturally these requirements have emerged.

At Monette, you learned to build systems that solve business problems. During Strata's configuration development, you learned to build systems with explicit behavioral contracts, architectural boundaries and automated verification.

Now you're approaching another question entirely:

**How do I continuously evolve a business-critical system without compromising the organization that depends on it?**

That is a substantial new engineering discipline in its own right.

But we are not opening another lab on Christmas Eve. 💀🤣 The forecast engine is the immediate mission. Everything else can wait for its appropriate stage.

# Strata — Deployment Literacy Roadmap

**Established:** December 24, 2026  
**Status:** Deferred learning roadmap  
**Scope:** Strata Configuration and Strata Forecast

## 1. Purpose

Bridge the gap between developing reliable software and operating, maintaining, and continuously evolving a reliable production system. Technologies are introduced to solve identifiable operational problems, not as adoption targets in themselves.

### Existing foundation

- React/JavaScript/Vite frontend; Python 3.13.16, Poetry and FastAPI backend.
- SQLite during development; PostgreSQL and Azure planned for production.
- Separate configuration and forecast repositories.
- Behavioral contracts, regression testing, dependency lockfiles and explicit architectural boundaries.
- Configuration baseline: 522 backend and 498 frontend tests passing at completion of Phase 1 configuration development.

The following areas are learning gaps to investigate, not claims that every capability is absent or that every listed technology must be adopted.

## 2. Learning roadmap

### 2.1 Versioning and release management

**Problem:** Identify exactly what is deployed, communicate compatibility changes, and reproduce or recover a previous release.

**Concepts and technologies:**
- Semantic Versioning (SemVer): MAJOR.MINOR.PATCH, with a defined compatibility contract.
- Git annotated tags, GitHub Releases, release notes and CHANGELOG.md.
- `package.json`, `pyproject.toml`, npm and Poetry lockfiles.
- Immutable build identifiers, commit SHAs and release manifests.

**Practical exercise:** Tag a candidate release in each repository and record the compatible configuration, forecast and database schema versions in a release manifest. Rebuild from the tagged commits.

**Exit criterion:** Every deployed version can be traced to exact source commits and dependencies. Understand why business Phase 2 need not be software v2.0.0. Decide whether package versions should be independent of platform releases; do not synchronize them without a reason.

### 2.2 Source control and change isolation

**Problem:** Continue development without allowing unfinished or defective changes to compromise production.

**Concepts and technologies:** Git feature branches, pull requests, GitHub rulesets/branch protection, required status checks, merge strategies, revert and cherry-pick.

**Practical exercise:** Create a feature branch, open a pull request, intentionally fail a required check, fix it and merge. Verify that direct pushes to main are blocked for normal development, including applicable administrator bypass settings.

**Exit criterion:** Main remains releasable; changes enter through a validated workflow. Production runs a specific release rather than following the moving main branch. Prefer short-lived branches over elaborate GitFlow unless a demonstrated need arises.

### 2.3 Continuous integration (CI)

**Problem:** Local success does not guarantee reproducibility or compatibility with the integrated codebase. Manual validation is repetitive and easy to omit.

**Concepts and technologies:** GitHub Actions, workflow YAML, runners, jobs, steps, triggers, `actions/checkout`, `actions/setup-node`, `actions/setup-python`, Poetry, npm ci, pytest, Vitest, Vite build, dependency caching, test artifacts and required checks.

**Practical exercise:** Create `.github/workflows/ci.yml` in each repository. Run backend and frontend jobs independently on pull requests and pushes to main. Install from lockfiles, select the intended runtime versions, run tests in non-watch mode and build the frontend. Add cross-repository integration checks where contracts require them. Pin trusted action versions and use minimal token permissions.

**Exit criterion:** A clean runner reproduces validation; failing checks prevent merges. Test the gate by deliberately introducing a regression. Recognize that passing tests is evidence, not proof of complete correctness.

### 2.4 Packaging and runtime reproducibility

**Problem:** The software works locally but fails on another machine because of runtime, dependency or operating-system differences.

**Concepts and technologies:** Vite production builds, ASGI/Uvicorn, Docker, Dockerfile, multi-stage builds, Docker Compose, OCI images, container registries (Azure Container Registry or GitHub Container Registry), image digests.

**Practical exercise:** Produce a frontend build and backend runtime artifact; optionally containerize them and run a local multi-service environment. Ensure runtime configuration is injected rather than baked into artifacts. Never embed secrets in frontend bundles.

**Exit criterion:** The same identifiable artifact can run in staging and production. Understand managed non-container deployment as an alternative; Docker is not mandatory.

### 2.5 Cloud infrastructure, networking and security

**Problem:** Make Strata available to authorized users reliably without exposing sensitive client financial data or requiring manual server administration.

**Concepts and technologies:** Azure App Service or Azure Container Apps (evaluate alternatives), Azure Database for PostgreSQL Flexible Server, Azure Static Web Apps where suitable, DNS, HTTPS/TLS, reverse proxies, CORS, firewall rules, virtual networks, Microsoft Entra ID, managed identities, Azure Key Vault, Azure RBAC. Bicep or Terraform for infrastructure as code when justified.

**Practical exercise:** Provision a non-production environment with HTTPS, restricted database access, least-privilege identities and separate secrets. Document the request path from browser to API to database. Validate authentication and client-level authorization independently.

**Exit criterion:** Understand service boundaries, network exposure, access controls, recurring costs and operational ownership. Select hosting based on actual workload and organizational requirements, not on this list alone.

### 2.6 Database migration and lifecycle management

**Problem:** Preserve financial data and business invariants while moving from SQLite to PostgreSQL and evolving schemas without corrupting production.

**Concepts and technologies:** PostgreSQL transactions, isolation, constraints, indexes, connection pooling (e.g. psycopg_pool), SQL migration scripts or Alembic where appropriate, pg_dump/pg_restore, managed backups and point-in-time recovery.

**Practical exercise:** Rehearse SQLite-to-PostgreSQL migration using representative non-production data. Verify row counts, keys, numeric precision, revision resolution, allocation totals and forecast outputs. Re-test concurrency, including debt schedule consolidation and atomic writes. Rehearse schema changes and restoration.

**Exit criterion:** Migration is repeatable and verified; backup restoration is demonstrated. Define recovery point and recovery time objectives. Understand why application rollback does not automatically reverse database changes. Prefer compatible expand/contract schema changes when feasible.

### 2.7 Continuous delivery and deployment (CD)

**Problem:** Release validated changes predictably without accidentally deploying unapproved code or leaving incompatible components running together.

**Concepts and technologies:** GitHub Actions deployment workflows, GitHub Environments, deployment approvals (subject to plan support), Azure workload identity federation/OIDC, artifact registries, staging environments, smoke tests, Azure deployment slots or Container Apps revisions where supported.

**Practical exercise:** Build once, deploy the same artifact to staging, run smoke and integration tests, approve promotion and deploy to production. Rehearse rollback to the previous compatible release. Record deployed versions of both repositories and schema migration status.

**Exit criterion:** Deployment is repeatable, auditable and separately authorized from merging. Understand continuous delivery versus continuous deployment; begin with deliberate production approval rather than automatic deployment on every merge.

### 2.8 Observability and incident response

**Problem:** Detect failures that tests did not anticipate, identify affected users and recover without guessing.

**Concepts and technologies:** Structured Python logging, correlation IDs, health/readiness endpoints, Azure Monitor, Application Insights, Log Analytics, OpenTelemetry, metrics, alerts and incident runbooks.

**Practical exercise:** Simulate an API failure, database outage and failed forecast. Trace a request, inspect errors and verify an alert. Ensure financial values, credentials and other sensitive information are not unnecessarily logged.

**Exit criterion:** Detect and diagnose failures, identify the deployed version, determine impact and execute documented recovery procedures. Distinguish infrastructure availability from correctness of financial outputs.

### 2.9 Ongoing maintenance and operational governance

**Problem:** Dependencies, credentials, infrastructure costs and security risks change even when application code does not.

**Concepts and technologies:** Dependabot, GitHub dependency review and secret scanning (availability varies), npm audit, pip-audit, Azure Cost Management, budgets, access reviews, backup retention, incident reviews and maintenance windows.

**Practical exercise:** Process a dependency update through CI and staging, review access permissions, establish cost alerts and document ownership of incidents and releases.

**Exit criterion:** Maintenance is an explicit recurring responsibility, not an emergency-driven activity. Security findings are triaged rather than blindly applying updates.

## 3. Proposed sequencing

| Stage | Learning and implementation |
|---|---|
| Current mission | Forecast integration; defer unrelated deployment experimentation. |
| After integration | Release identity, branch protection, CI and cross-system contracts. |
| Cloud migration | Hosting, runtime packaging, security, PostgreSQL migration and recovery. |
| Before operational launch | Staging, controlled deployment, rollback rehearsal, monitoring and incident runbooks. |
| After launch | Improve automation, infrastructure as code, cost management and maintenance based on actual needs. |

These are dependency-oriented stages, not committed dates. Basic CI can be introduced earlier if it reduces integration risk.

## 4. Minimum production-readiness checklist

- [ ] Exact release and compatible component versions identifiable.
- [ ] Main protected; automated regression and build checks required.
- [ ] Production deployment independent of ordinary merges.
- [ ] Staging environment and representative end-to-end validation available.
- [ ] Secrets isolated; authentication, authorization and database access verified.
- [ ] PostgreSQL migration and backup restoration rehearsed.
- [ ] Rollback or forward-recovery procedure documented and tested.
- [ ] Health checks, logs, alerts and operational ownership established.
- [ ] Financial correctness checks and failure behavior verified.

## 5. Reference reading

- Semantic Versioning: https://semver.org/
- Git documentation: https://git-scm.com/docs
- GitHub Actions: https://docs.github.com/en/actions
- GitHub repository rules: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository
- Docker: https://docs.docker.com/
- Azure architecture: https://learn.microsoft.com/en-us/azure/architecture/
- Azure PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/
- PostgreSQL: https://www.postgresql.org/docs/
- OpenTelemetry: https://opentelemetry.io/docs/

## 6. Guiding policy

Learn the operational problem first, evaluate the available mechanisms second, and adopt the simplest mechanism that meets the required guarantees. Use contracts, experiments, implementation, verification and decision logs just as in application development.

This roadmap proposes candidate technologies and a learning sequence, not final architecture decisions. Azure service selection, GitHub plan capabilities, deployment topology, release numbering, recovery objectives and production approval ownership remain to be determined. No live service configuration or current product pricing has been verified.
