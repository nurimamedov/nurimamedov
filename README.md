# Nuri Mamedov

DevOps and test automation engineer in Belgrade. I build the pipelines and test environments teams use to ship software, and the tools they reach for when a build goes red.

**Start here: [Graphite, an interactive demo of my test environment portal](https://graphite.nurijobs.duckdns.org/#/stands).** Open a stand, compare two runs or inspect Kubernetes logs. The demo uses fictional data and does not touch live infrastructure.

## Code you can run

- [Jenkins Pipeline Toolkit](https://github.com/nurimamedov/jenkins-pipeline-toolkit): run independent stages in parallel, retry only the exit codes you expect to recover from, and check whether services are actually ready. Groovy shared library with an example Jenkinsfile and Helm chart.
- [Test Environment Readiness](https://github.com/nurimamedov/test-env-readiness): start the same toy services in sequence or in parallel. The timer stops only when TCP, HTTP and service registration all agree.
- [Jenkins Run Diagnose](https://github.com/nurimamedov/jenkins-run-diagnose): compare a failed run with the last green one. It shows which stage failed, what took longer and which warnings are new. Runs offline on JSON snapshots.
- [Kotlin API Tests](https://github.com/nurimamedov/kotlin-api-tests): follow one order from HTTP 201 to the PostgreSQL row and the matching RabbitMQ event. The integration test checks the routing key and verifies that an unrelated queue gets nothing.

## Tools from my CI work

The code below ran in production CI. Product, host and repository names are replaced with neutral ones; the logic and tests are unchanged.

- [jx](https://github.com/nurimamedov/jenkins-control): a Jenkins control plane for AI agents and scripts. Every command returns one JSON envelope with explicit evidence limits; failed builds are diagnosed by stage and compared with the last green one; writes are planned, approved and journaled so a lost response never triggers a second build. 612 tests.
- [Jenkins shared library](https://github.com/nurimamedov/jenkins-shared-library): locks without the Lockable Resources plugin, merge request failure reports with inline comments, flaky-test detection, build reuse across stands, notifications. 195 Spock tests and notes on Groovy that breaks under Jenkins CPS.
- [Allure TestOps MCP server](https://github.com/nurimamedov/allure-testops-mcp) (fork): Allure 4.22 routes, AQL normalization, launch triage by root cause, launch comparison and audited writes.
- [jkit](https://github.com/nurimamedov/jkit) (fork): the Go Jenkins client behind jx, with stricter credential handling, bounded reads and verified job creation.
- [allure-task](https://github.com/nurimamedov/allure-task): an agent skill that traces every expected result of an Allure case to an assertion and checks that a test run belongs to the current source.

## Where these ideas came from

- **Test environments: about 40 min to about 8.** I ran independent install steps in parallel, pulled images during VM provisioning and prepared PostgreSQL data in advance. In one run, Jenkins finished nearly seven minutes before the environment was usable. I added readiness checks after the data import.
- **CI/CD on two earlier telecom projects.** I maintained 30+ Jenkins pipelines for a 40-person team, moved CI from TeamCity to Jenkins and repos from Bitbucket to GitLab. I reworked one product build from about 45 minutes to about 10.
- **Regression triage.** I worked through failures in a suite of 5,000+ scenarios, separating product defects from test-data conflicts and mismatched service versions.

The repos above are standalone examples with synthetic data. The numbers in the work notes describe the original projects, not these demos.
