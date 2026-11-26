# Nuri Mamedov

DevOps and test automation engineer in Belgrade. I build the pipelines and test environments teams use to ship software, and the tools they reach for when a build goes red.

**Start here: [Graphite, an interactive demo of my test environment portal](https://graphite.nurijobs.duckdns.org/#/stands).** Open a stand, compare two runs or inspect Kubernetes logs. The demo uses fictional data and does not touch live infrastructure.

## Code you can run

- [Jenkins Pipeline Toolkit](https://github.com/nurimamedov/jenkins-pipeline-toolkit): run independent stages in parallel, retry only the exit codes you expect to recover from, and check whether services are actually ready. Groovy shared library with an example Jenkinsfile and Helm chart.
- [Test Environment Readiness](https://github.com/nurimamedov/test-env-readiness): start the same toy services in sequence or in parallel. The timer stops only when TCP, HTTP and service registration all agree.
- [Jenkins Run Diagnose](https://github.com/nurimamedov/jenkins-run-diagnose): compare a failed run with the last green one. It shows which stage failed, what took longer and which warnings are new. Runs offline on JSON snapshots.
- [Kotlin API Tests](https://github.com/nurimamedov/kotlin-api-tests): follow one order from HTTP 201 to the PostgreSQL row and the matching RabbitMQ event. The integration test checks the routing key and verifies that an unrelated queue gets nothing.

## Where these ideas came from

- **Test environments: about 40 min to about 8.** I ran independent install steps in parallel, pulled images during VM provisioning and prepared PostgreSQL data in advance. In one run, Jenkins finished nearly seven minutes before the environment was usable. I added readiness checks after the data import.
- **CI/CD on two earlier telecom projects.** I maintained 30+ Jenkins pipelines for a 40-person team, moved CI from TeamCity to Jenkins and repos from Bitbucket to GitLab. I reworked one product build from about 45 minutes to about 10.
- **Regression triage.** I worked through failures in a suite of 5,000+ scenarios, separating product defects from test-data conflicts and mismatched service versions.

The repos above are standalone examples with synthetic data. The numbers in the work notes describe the original projects, not these demos.
