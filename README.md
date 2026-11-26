# Nuri Mamedov
DevOps and test automation engineer based in Belgrade. I build CI/CD, test environments and diagnostics for teams shipping telecom and payment software.

## Selected work
- Reduced test environment setup from about 40 minutes to about 8 by running independent installation steps in parallel, pulling images during VM provisioning and using pre-seeded PostgreSQL data.
- Measured an almost seven-minute gap between a successful Jenkins job and a usable environment. Added checks for registered services, HTTP and TCP after data import.
- On two earlier telecom projects, maintained 30+ Jenkins pipelines for a 40-person team and migrated CI from TeamCity to Jenkins and repositories from Bitbucket to GitLab. Reworked one product build from about 45 minutes to about 10.
- Investigated failures in a regression suite of 5,000+ scenarios, separating product defects from test-data conflicts and mismatched service versions.

## Portfolio demos
- [Jenkins Pipeline Toolkit](https://github.com/nurimamedov/jenkins-pipeline-toolkit): Groovy shared-library steps for dependency-ordered stages, retries and readiness checks.
- [Test Environment Readiness](https://github.com/nurimamedov/test-env-readiness): measure when a Compose environment is usable, using HTTP, TCP and service registration.
- [Jenkins Run Diagnose](https://github.com/nurimamedov/jenkins-run-diagnose): compare a failed run with a known-green baseline using synthetic snapshots.
- [Kotlin API Tests](https://github.com/nurimamedov/kotlin-api-tests): test an order across REST, PostgreSQL and RabbitMQ.
