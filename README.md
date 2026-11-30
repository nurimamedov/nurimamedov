# Nuri Mamedov

I'm a DevOps and QA automation engineer in Belgrade. At Nexign I write Kotlin API tests for telecom billing and build the Jenkins pipelines and test environments the team uses to run them.

In the [Graphite demo](https://graphite.nurijobs.duckdns.org/#/stands), you can open a test environment, compare two runs or inspect Kubernetes logs. The demo uses fictional data and performs no live infrastructure operations.

## Code you can run

- [Jenkins Pipeline Toolkit](https://github.com/nurimamedov/jenkins-pipeline-toolkit): run independent stages in parallel, retry only the exit codes you expect to recover from, and check whether services are actually ready. Groovy shared library with an example Jenkinsfile and Helm chart.
- [Test Environment Readiness](https://github.com/nurimamedov/test-env-readiness): start the same toy services in sequence or in parallel. The timer stops only when TCP, HTTP and service registration all agree.
- [Jenkins Run Diagnose](https://github.com/nurimamedov/jenkins-run-diagnose): compare a failed run with the last green one. It shows which stage failed, what took longer and which warnings are new. Runs offline on JSON snapshots.
- [Kotlin API Tests](https://github.com/nurimamedov/kotlin-api-tests): follow one order from HTTP 201 to the PostgreSQL row and the matching RabbitMQ event. The integration test checks the routing key and verifies that an unrelated queue gets nothing.

## Jenkins and Allure tools

I adapted jx and the Jenkins shared library from CI work. They use neutral product, host and repository names. The other projects below are two forks and my test-writing skill.

- [jx](https://github.com/nurimamedov/jenkins-control): a Jenkins CLI for agents and scripts. It returns a consistent JSON response, shows where builds failed and compares them with the last successful run. Write requests go through an approval step and a journal so jx can check what happened after a lost response. 612 tests.
- [Jenkins shared library](https://github.com/nurimamedov/jenkins-shared-library): locks without the Lockable Resources plugin, merge request failure reports with inline comments, flaky-test detection, build reuse across stands, notifications. 195 Spock tests and notes on Groovy that breaks under Jenkins CPS.
- [Allure TestOps MCP server](https://github.com/nurimamedov/allure-testops-mcp) (fork): Allure 4.22 routes, AQL normalization, launch triage by suspected cause, launch comparison and audited writes.
- [jkit](https://github.com/nurimamedov/jkit) (fork): the Go Jenkins client behind jx, with stricter credential handling, bounded reads and verified job creation.
- [allure-task](https://github.com/nurimamedov/allure-task): an agent skill that traces every expected result of an Allure case to an assertion and checks that a test run belongs to the current source.

## At work

- I ran independent install steps in parallel, pulled images during VM provisioning and prepared PostgreSQL data in advance. Two test environments were ready in about eight minutes each. I estimate the old setup took about 40 minutes. In one run, Jenkins finished nearly seven minutes before the environment was usable. I added readiness checks after data import.
- **CI/CD on two earlier telecom projects.** I maintained 30+ Jenkins pipelines for a 40-person team, moved CI from TeamCity to Jenkins and repos from Bitbucket to GitLab. I reworked one product build from about 45 minutes to about 10.
- **Regression triage.** I worked through failures in a suite of 5,000+ scenarios, separating product defects from test-data conflicts and mismatched service versions.

The four runnable examples use synthetic data. The setup times and pipeline counts above come from my work at Nexign.
