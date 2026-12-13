# Automation Dashboard

Synthetic job runtime data for Red Hat Ansible Automation Platform (AAP).
Source version: **0.0.2** ([VERSION](VERSION)). This repository owns the simulated
workload and its five AAP job-template definitions. It does not install the
Dashboard product or configure ingestion, ROI assumptions or subscriptions.

## Workload and templates

[roi_demo.yml](roi_demo.yml) gathers facts, prints the start time, runs
`sleep 1200` on every selected host, refreshes the time fact and prints completion.
It performs no maintenance. The twenty-minute runtime is synthetic and cannot
establish actual time savings. The original workload remains unchanged.

The [aap-content](aap-content) CoP filetree creates the `Automation Dashboard`
SCM project, the `automation_dashboard` and `sim_roi` labels, and these five templates:

- Patch RHEL Servers - simroi
- Deploy Application Updates - simroi
- Security Compliance Scan - simroi
- Database Backup - simroi
- Firewall Rule Update - simroi

Every template uses `roi_demo.yml` with the same inventory and Machine credential.
They inherit the platform's default execution environment and timeout (`0`), have
no survey or extra variables, and do not prompt for inventory, credential, variables
or limit. Names distinguish the demo activity; workloads are identical. The SCM
project uses this repository's `main` branch, cleans on update and updates on launch,
as in the inspected configuration. Pin `scm_branch` to an approved revision when
promoting an immutable baseline; that is a deliberate change to the current policy.

## Project and simulated-workload labels

Use `automation_dashboard` on this project's label-capable AAP objects. The
additional `sim_roi` label belongs only on job templates that run the synthetic
workload and on their existing schedules. All five templates above qualify.
It supersedes the former `sim-roi` spelling. Do not attach `sim_roi` to inventories,
workflow templates or unrelated project content; SCM Project objects do not
support Controller labels.

The caller's label-only rollout must also synchronize existing schedules of the
five synthetic templates. This tree creates no schedules and supplies no schedule
recurrence or enablement change. Preserve every existing schedule's enabled state,
recurrence and other launch settings. The five template definitions carry both
labels; the schedule associations are applied through the existing caller rather
than inventing duplicate schedule definitions here.

The user approved this naming and scope on 2026-12-13. Source definitions and
the real CoP-reader check pass for version 0.0.2. The coordinated live rollout
and independent readback remain pending; this is not deployed acceptance.

## Configuration as code

The content uses the existing AutoDeploy CoP **create** filetree layout and
`controller_projects`, `controller_labels` and `controller_templates` interfaces.
The implementation uses the established `infra.aap_configuration_extended`
filetree reader (4.13.1) and `infra.aap_configuration` dispatcher (4.11.1), which
wraps the certified `ansible.controller` modules (4.8.11 in the existing deployer).
No custom module, API importer or additional execution environment is required.
The pinned CoP reader was checked against these definitions. Select a gateway-
authenticated collection/runtime baseline compatible with the target AAP; the
[AAP 2.7 CaC documentation](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/configure-set_up_automation_environment_for_casc)
requires gateway authentication. This source change does not migrate the deployer
or claim a new certified-runtime acceptance.

Prerequisites in the selected target:

| Input / prerequisite | Purpose |
| --- | --- |
| Organization `Default` | Owns the project, label and templates. |
| `dashboard_roi_inventory` | Required name of an existing, approved test inventory. |
| `dashboard_roi_machine_credential` | Required name of an existing Machine credential for those hosts. |
| Default execution environment | Must gather facts and run `sleep` on the test hosts. |
| Existing CaC gateway authentication and TLS trust | Supplied by the caller through its approved protected mechanism. |

Supply the two `dashboard_roi_*` names through the caller's existing protected
configuration. [examples/roi_inputs.yml](examples/roi_inputs.yml) shows generic
values only. Missing variables fail when template definitions are rendered;
there is no fallback to another inventory or credential. Inventory hosts, account
names, connection settings and credential secrets are external prerequisites;
this tree neither creates nor exports them. Do not copy real values into this
public repository or select a new Vault credential source implicitly.

To import with the existing CoP caller:

1. Load the protected input variables and established gateway credentials.
2. Set `dir_orgs_vars` to this checkout's `aap-content` directory and
   `controller_configuration_filetree_read_layout: create`.
3. Run `infra.aap_configuration_extended.filetree_read`, then
   `infra.aap_configuration.dispatch`. Keep `aap_configuration_secure_logging: true`
   and TLS verification enabled. The standard dispatch order creates labels and
   synchronizes the project before creating the job templates.
4. Check the completed CaC job and object relationships. Reapply on an authorized
   test target to establish idempotency before claiming recreation works.

For AutoDeploy catalog integration, the owning source is
`kvegh/Automation_Dashboard`, content directory `aap-content`. Keep definitions here;
an existing catalog entry should reference this tree instead of duplicating it.
The catalog caller must supply the required protected inputs. Catalog registration
and its protected-input wiring were not changed or deployed by this source work.
No Dashboard-specific private companion exists in the inspected repository inventory;
none was created.

An import creates definitions only. It launches no ROI jobs and defines no schedules.
It does not delete or disable any schedules already present on a target. Existing
schedule decisions and unrelated objects remain outside this tree's ownership.
Launching the workload needs separate target/host-limit approval and enough capacity
for twenty minutes plus connection/fact overhead; inherited timeout must permit it.

## Verification

The focused reader test exercises the actual CoP file discovery and variable
rendering without contacting AAP. With the versions above already available:

```sh
ansible-playbook -i localhost, tests/read_cac.yml
ansible-playbook --syntax-check -i localhost, roi_demo.yml
ansible-lint --offline --profile production --strict .
```

[tests/read_cac.yml](tests/read_cac.yml) is one integration check with five template
scenarios. It checks the complete project/label/template set, rendered fixture
references, unchanged launch behavior and absence of credential/schedule definitions.
Its generic fixture requires no credential. These checks do not run the synthetic
workload or test the Dashboard UI, data ingestion or ROI calculation.

On 2026-12-12, the reader test passed with zero changes in the existing AutoDeploy EE
(ansible-core 2.20.10, CoP reader 4.13.1), network disabled and source read-only.
The unchanged workload passed syntax checking in that EE. Strict production lint
passed for all six YAML files, with no findings, using the existing Python 3.12
entry point and ansible-lint 26.8.0. A broken default lint launcher was resolved by
using that already-installed entry point; no dependency was installed. These are
source checks, not formal review acceptance. APME and a live apply/reapply were not
run. No new ROI job ran, and deployed behavior is unverified for this revision.

A separately authorized functional test must apply/reapply to the approved test
AAP, verify all five templates and their actual dependencies, run a representative
job to completion on an approved host, and confirm matching activity in the selected
analytics/Dashboard product. Check the expected start/completion output and runtime.
The full Dashboard ingestion/ROI workflow has no automated functional test here;
repository-only recreation and savings calculations remain unverified.

For label patch 0.0.2, the updated real CoP-reader test passed 107 tasks with zero
changes/failures using the existing native ansible-core 2.16.19, Python 3.12.14 and
reader 4.13.1. The unchanged workload passed syntax checking. Strict offline
production lint with ansible-lint 26.8.0 passed all six YAML files with no findings.
The initial reader invocation omitted the existing pinned collection directory;
selecting that directory resolved role discovery without installing dependencies.
These source checks do not qualify a new AAP execution-environment baseline.
No AAP labels, schedule settings or workloads were changed by these checks.

Read [design_decisions_history.md](design_decisions_history.md) for historical intent,
source decisions and verification limits. AAP provisioning belongs to
[AutoDeploy](https://github.com/kvegh/aap-autodeploy-configascode). The older
[AutoDeploy labeling utility](https://github.com/kvegh/aap_autodeploy_configascode/blob/0b45904490c3add374f4aef5f4a7c74a68b709ff/utils/tag_jts.yml)
only labeled existing templates; this repository now owns their reusable definitions.
