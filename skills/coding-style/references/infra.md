# Infrastructure, CI/CD and containers

Load when a change touches CI workflows, infrastructure as code, containers, environments or deployment.

- Change infrastructure only as code (IaC, workflow files, Dockerfiles); never by hand in a console.
- Put the IaC plan output (create / change / destroy counts) in the report; any destroy or replace is marked **owner decision**.
- Pin everything: actions by version or commit, base images by digest, tools by version. No `latest`.
- Least privilege for service accounts and CI tokens; secrets only from a secret manager or CI secrets.
- Containers: minimal base image, multi-stage build, non-root user, no build tools in the final image.
- Deployments are reversible: the rollback steps are written down and tried at least once outside production.
- Health check endpoint, logs and alerts for the main failure modes.
- New paid resources state their estimated cost in the report.
- Agents never deploy to production, change production resources, or weaken branch protection or CI gates (`ci-gates`).
