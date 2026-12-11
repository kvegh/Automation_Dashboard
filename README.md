# Automation Dashboard

Usage statistics and return on investment (ROI) demo data for Red Hat Ansible
Automation Platform (AAP). This repository supplies a simulated maintenance
playbook; the dashboard and its AAP configuration are separate from this code.

## Current state

The executable baseline is [roi_demo.yml](roi_demo.yml), introduced in
[62f7c50](https://github.com/kvegh/Automation_Dashboard/commit/62f7c502f617d5adc2d16b14bb41923d9ae33324).
It gathers facts, prints the start time, runs `sleep 1200` on each selected host,
refreshes the time fact and prints completion. It performs no maintenance or
business workflow. The twenty-minute wait deliberately produces runtime data;
it does not measure time saved by real automation.

There is no application server, dashboard installer, AAP configuration export,
collection requirements file, release/version metadata or automated functional
test in this repository. No release version is established. Source publication
and historical references to job templates do not establish a working dashboard,
recent successful runs, ingested data or correct ROI calculations. Those outcomes
remain unverified by this repository review (2026-12-11).

Read [design_decisions_history.md](design_decisions_history.md) for the original
scope, evidence, open setup work and the distinction between requests and outcomes.

## Interfaces and related ownership

Several job templates can use the same `roi_demo.yml` under different descriptive
names to make a varied demo activity list. Their task execution is identical;
the playbook has no runtime parameter or per-template workload variation.

The original grouping reference is
[`utils/tag_jts.yml` in aap_autodeploy_configascode](https://github.com/kvegh/aap_autodeploy_configascode/blob/0b45904490c3add374f4aef5f4a7c74a68b709ff/utils/tag_jts.yml).
That historical utility assigns the generic `sim-roi` label to five simulated
maintenance job templates. It manages labels on existing templates; it does not
create those templates or configure dashboard installation, data collection or
ROI assumptions. Its controller settings and authentication are external inputs.
This is an ownership/reference link, not an instruction to run that legacy
utility unchanged or evidence of current certified-content compatibility.

The [AAP-advanced-features umbrella](https://github.com/kvegh/AAP-advanced-features)
indexes this repository as a submodule. The executable demo belongs here; an
umbrella checkout alone does not supply missing dashboard setup. AAP provisioning
and configuration belong to the [AutoDeploy project](https://github.com/kvegh/aap-autodeploy-configascode),
whose current README and protected configuration rules govern that work.
No Dashboard-specific private companion was identified in the accessible
repository inventory during this review; none was created.

## Setup and use prerequisites

There is no complete repository-based deployment procedure yet. Before an
otherwise authorized demo launch, identify the target AAP version, source project
and revision, execution environment, inventory and host limit, machine credential,
job timeout, template names/labels and schedule or launch count. Obtain the actual
values through the owning project's existing protected configuration and approved
credential mechanism. Keep hostnames, usernames and credentials out of this public
repository; do not select a new credential source implicitly.

The playbook targets `all` hosts in the selected inventory. Use an explicitly
approved test inventory and host limit. Targets must support Ansible fact gathering
and the `sleep` command. Each selected host waits for 1,200 seconds, in addition to
connection and fact-gathering overhead; the job timeout and available execution
capacity must accommodate this. There is no evidence here resolving the original
question about connection survival for every target/runtime combination.

After the platform is configured and a launch is authorized, a job template points
to `roi_demo.yml`. Confirm its inventory, limit, credentials and timeout before
launching it. Decide which analytics/dashboard product and version is actually in
use before configuring data collection: the original README referred to Automation
Analytics, while dashboard setup remained a TODO. Consult the official documentation
for that target, for example [AAP 2.7 dashboard release information](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/whats_new-new_features_and_enhancements)
when evaluating AAP 2.7. This link does not select or verify the deployed version.

## Verification and continuation

With an existing Ansible installation, a non-executing syntax check is:

```sh
ansible-playbook --syntax-check -i localhost, roi_demo.yml
```

This only checks playbook syntax. A representative functional check, after a
separately authorized launch, must establish successful execution on the intended
test host, start/completion output and the expected wait, then confirm that the
selected analytics/dashboard receives the matching job and groups it as intended.
ROI acceptance also needs documented manual-effort/cost assumptions; simulated
runtime alone cannot establish savings. No automated command for this deployed
workflow exists yet, and no functional/recreation test ran in this documentation
review. Dashboard functionality and repository-only recreation remain unverified.

The existing TODO, added in
[b3b5bd5](https://github.com/kvegh/Automation_Dashboard/commit/b3b5bd5007974957d9acaf7aa5eccc3fc9af260c),
is to **automate all Dashboard setup in AAP**. The next safe step is to clarify the
intended product/version, configuration ownership, protected inputs and acceptance
scope before implementing that TODO. No installation design, deployment, workload
expansion or formal review is approved by this continuation document. Read the
current repository instructions and current task state before resuming; historical
requests are evidence, not reusable operational permission.

Project knowledge is maintained in the owning Git repositories and established
protected inputs. Restoring old chats, a previous task database or a shared database
service is not a prerequisite for understanding or continuing this project.
