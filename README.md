# Container Lifecycle on Azure: the CareBridge Worker

[![Container worker lifecycle from source to execution](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[Editable draw.io diagram](docs/diagrams/architecture.drawio)

## Business problem

Staff rely on CareBridge appointment and visit reports to see current information. A worker retrieves those reports through a browser, so a release with an incompatible browser or missing library can interrupt imports. When a report is late, the team needs to trace which version ran and whether the application received the file.

## Build and verify a container job

1. **Build the worker image.** Follow the [build guide](docs/BUILD-YOUR-OWN.md) to package a fictional report worker, Chromium and its Linux dependencies. Run the image locally and inspect the report output to confirm the browser actually launched.
2. **Publish the tested image.** Push it to Azure Container Registry and record the registry digest. Use that digest when selecting the image for a manual Azure Container Apps Job.
3. **Verify an execution.** Give the job identity pull access, start the job once, and check its configured image against the recorded digest. Save the execution status and logs alongside that digest so another engineer can trace the run back to the build.

[Docker and Azure commands](docs/COMMANDS.md)

## Optional local check

With Git, Node.js 22 or later, and npm installed, run:

```bash
git clone https://github.com/truthofsource/azure-container-lifecycle.git
cd azure-container-lifecycle
npm test
npm run demo
```

The tests and demo use built-in Node.js modules. You can run them immediately after cloning, without installing packages or signing in to Azure.

Look at the last line of the demo. In one run, it previews one fictional report (`previewed`), records the import (`committed`), then sees the same report again (`unchanged`). The `networkRequests` count is zero. This exercises the worker’s import logic locally.

## Tools used and what they do

| Tool | Role |
| --- | --- |
| Node.js, Playwright and Chromium | Sign in to CareBridge, retrieve reports and track each file through import. |
| Docker and BuildKit | Package the worker with its browser and Linux dependencies. |
| GitHub Actions and Trivy | Run build checks and check images for known vulnerabilities. The public workflow runs on demand. |
| Azure Container Registry | Store the image and identify the exact build by its digest. |
| Azure Container Apps Jobs | Run the selected image. The platform defines the job in ARM, and the repository includes a separate [Terraform teaching example](infra/). |

## What was verified

The recorded checks passed **18 worker tests** and **six image-selection tests**. A fictional import committed a file once and recognized it on repeat. A separate browser check ran in local Edge. The Linux image build, image scan, registry push and Azure job execution remained unverified in the public example. [Validation record](docs/VALIDATION.md)

## Troubleshooting and production use

If a job finishes but a report is missing, check the import record before repeating the download. If the browser crashes on startup, test the image on the target CPU architecture. Before adding parallel jobs, measure browser memory and provider wait times, and verify that two workers cannot claim the same file. [Troubleshooting lessons](docs/LESSONS-LEARNED.md) · [Operations, scaling and costs](docs/OPERATIONS-AND-SCALING.md)

## Cleanup and rollback

Remove the disposable job and build resources after recording the test result. Keep the previous approved image digest for rollback and reconcile any pending imports before rerunning work. [Release and rollback example](examples/signed-container-delivery/README.md)
