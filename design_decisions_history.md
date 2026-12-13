# Design decisions history

This history was reconstructed on 2026-12-11 from published Git history and
accessible retained user-request evidence. Request dates do not establish a
successful deployment. Missing approval, timing and verification details are
explicitly unknown. No original transcript or protected deployment values are
required to use this document.

## 2026-09-22 — Keep the ROI workload simple

- **Request evidence:** retained user request dated 2026-09-22 21:56:42 CEST asked
  for a task that reads system time, waits twenty minutes and reads time again,
  and asked whether AAP would lose the connection. The full originating session
  was unavailable during reconstruction; no later answer or connection test was
  established from that request alone.
- **Decision and reason:** use a simulated wait to generate runtime for an ROI
  demonstration. This avoids needing a real maintenance workflow; measured runtime
  is synthetic and cannot establish actual business savings.
- **Implementation evidence:**
  [62f7c502f617d5adc2d16b14bb41923d9ae33324](https://github.com/kvegh/Automation_Dashboard/commit/62f7c502f617d5adc2d16b14bb41923d9ae33324)
  publishes the fact/debug/sleep implementation. Its commit time is 2026-11-01
  20:17:06 CET (converted from the recorded offset).
- **Limits:** no alternative workload evaluation or successful twenty-minute
  connection test was found. Keep the existing behavior; variable durations,
  randomized work or other workload features are not selected here.

## 2026-11-01 — Give the demo its own public repository

- **Approval evidence:** retained user request at 2026-11-01 20:16:48 CET explicitly
  requested a public repository named `Automation_Dashboard` containing the ROI
  playbook. The full original session was unavailable during reconstruction.
- **Implemented outcome:**
  [62f7c502f617d5adc2d16b14bb41923d9ae33324](https://github.com/kvegh/Automation_Dashboard/commit/62f7c502f617d5adc2d16b14bb41923d9ae33324)
  creates the README and playbook. Its commit message states that the playbook was
  moved out of the umbrella root, which should hold the index and submodule
  pointers. The current umbrella references this repository as a submodule.
- **Tradeoff:** a focused repository clarifies source ownership, but does not
  include the platform configuration or protected target inputs. No separate
  private Dashboard repository was identified in the accessible inventory.
  This is a review finding, not a decision to create or rename repositories.
- **Derived relationship:** the original README links the AutoDeploy
  [`utils/tag_jts.yml` source](https://github.com/kvegh/aap_autodeploy_configascode/blob/0b45904490c3add374f4aef5f4a7c74a68b709ff/utils/tag_jts.yml).
  Reading that source establishes label assignment to existing templates, not a
  complete Dashboard deployment. No approval date for the labeling design was
  recovered; its existence alone does not authorize running it now.

## 2026-11-01 — Record automated setup as unfinished work

- **Published intent:**
  [b3b5bd5007974957d9acaf7aa5eccc3fc9af260c](https://github.com/kvegh/Automation_Dashboard/commit/b3b5bd5007974957d9acaf7aa5eccc3fc9af260c),
  2026-11-01 20:37:59 CET, adds the TODO to automate all Dashboard setup in AAP.
- **Actual outcome:** a README TODO was published; that commit adds no installer,
  AAP configuration, schedules, protected input contract or acceptance tests.
  The available history does not establish a chosen installation architecture,
  approval for a particular implementation or a verified deployment.
- **Pending:** clarify the target product/version and acceptance scope before
  choosing an implementation. The older Automation Analytics wording is retained
  as historical intent and is not proof of a specific currently deployed dashboard.
  Consult version-matched official Red Hat documentation when work resumes.

## 2026-12-11 — Keep continuation knowledge in owning repositories

- **Approved direction:** the user selected repository documentation plus IaC and
  established protected inputs as the continuation baseline, and authorized this
  documentation review and publication. The 2026-12-11 confirmation also explicitly
  includes missing decision histories. Exact approval time for this repository is
  not independently established here.
- **Boundary and rationale:** distill necessary project facts into the README and
  this history so a fresh agent does not need chat restoration, the previous
  Beads database or a shared database service. Beads remains the live task tracker;
  its task ownership and existing holds still apply. This is not a database-removal
  or service-change decision.
- **Implemented documentation:** README now distinguishes the published synthetic
  workload, external labeling dependency, missing setup inputs, existing setup
  TODO, absent functional tests and unverified deployment/recreation. No executable
  content, platform configuration or version metadata was changed. The relevant
  documentation commit is recorded below.
- **Validation scope:** source/history review and focused documentation checks
  only. Historical template listings are insufficient to establish successful
  execution, ingestion or ROI correctness. No AAP job, installation, deployment,
  product formal review or fresh-agent recreation was run. Those outcomes remain
  unknown and require their own authorized scope.

### Documentation change reference

[147e6c930d2bf461452bf395ac7b8f285cf0064a](https://github.com/kvegh/Automation_Dashboard/commit/147e6c930d2bf461452bf395ac7b8f285cf0064a),
2026-12-11 18:17:53 CET, adds the continuation README and reconstructs this history.
It changes documentation only; the two historical workload/setup-intent commits
above remain the executable baseline and setup backlog evidence respectively.
A follow-up documentation commit records this reference without modifying code.


## 2026-12-12 — Own the five simulated ROI templates as code

- **User direction:** add the five existing simulated ROI jobs to CaC in the
  Dashboard repository. Exact request time is unavailable; this record uses the
  decision date in CET. Source delivery is distinct from live AAP application.
- **Decision:** use the established CoP create-layout `aap-content` tree for the
  shared SCM project, label and five templates. Retain descriptive names, unchanged
  `roi_demo.yml`, main/update-on-launch policy, inherited EE/timeout, no surveys,
  empty extra variables and fixed inventory/credential references.
- **Protected boundary:** require the inventory and Machine credential names from
  the caller's existing protected inputs. Do not export hosts or credential values,
  create a private repository, select a new Vault source or duplicate definitions
  in AutoDeploy. Existing target inventory, credentials, default EE and `Default`
  organization are prerequisites. This trades fully bundled environment recreation
  for the already established external protected-input ownership.
- **Scope:** no catalog change, platform installation, Dashboard ingestion setup,
  schedule registration or ROI job launch. The older broad automated-setup TODO is
  only partially fulfilled: reusable job definitions now exist; the remaining
  Dashboard product setup and catalog wiring remain unverified and unimplemented.
- **Implementation:** first numeric source version 0.0.1. The source change adds
  only declarative content, generic input examples and a read-only CoP-reader test;
  it leaves the simulated workload unchanged. Commit reference follows publication.
- **Selection:** the existing CoP roles wrap certified controller modules and
  already support the needed objects. A custom exporter/importer or new collection
  provides no needed capability here. Current official AAP 2.7 gateway-authentication
  guidance was consulted; this change adds no authentication implementation or
  deployer migration.
- **Verification:** actual CoP reader 4.13.1 with core 2.20.10 parsed the whole tree
  and rendered five fixture scenarios, network disabled, zero changes. Workload
  syntax check and strict production lint passed. The host lint launcher initially
  lacked its Ansible import; the existing Python 3.12 entry point resolved it without
  installation. No APME, live apply/reapply, fresh deployment or ROI run occurred.
  Formal review acceptance and deployed functionality are not established.

### ROI CaC implementation reference

[0520c76102e7188a8512ce746722970c781e1cdf](https://github.com/kvegh/Automation_Dashboard/commit/0520c76102e7188a8512ce746722970c781e1cdf)
contains source version 0.0.1, the three content definitions, fixture reader test
and associated README. This follow-up records the implementation reference without
changing that source. Publication is distinct from live application; live validation
remains outside the source-delivery scope.


## 2026-12-13 — Separate project and synthetic-workload labels

- **User direction:** replace old project label names with the selected names on
  job templates, workflow job templates, inventories and schedules. Specifically
  keep `sim_roi` beside `automation_dashboard` only on the job templates and
  schedules that create the simulated workload. This supersedes `sim-roi`.
- **Decision:** declare both labels and attach exactly those two names to all
  five owned `roi_demo.yml` templates. `sim_roi` is not an inventory or workflow
  classification. Preserve workload code, template names, references, launch
  prompts, timeouts, source policy and schedule enabled/recurrence settings.
- **Schedule ownership:** existing matching schedules receive label associations
  through the caller's label-only rollout. This source adds no schedule definitions,
  recurrence policy, schedule activation or ROI job execution.
- **Implementation:** source patch 0.0.2. The existing real CoP-reader test now
  checks the two declared labels and the exact two-label set on every template.
  Source commit is pending the coordinating agent's serialized publication.
- **Source verification:** real CoP reader 4.13.1 passed 107 tasks, zero changes
  and failures, on existing native ansible-core 2.16.19/Python 3.12.14. Workload
  syntax passed. Strict offline production lint 26.8.0 passed all six YAML files
  with no findings. The first reader command lacked its explicit installed
  collection search path; selecting the existing pinned directory fixed discovery
  without installing anything. Check completion recorded 2026-12-13 10:39:55 CET;
  exact check completion times were not retained.
- **Status:** serialized publication and the coordinated main/test-target
  label-only application remain pending. No AAP label/schedule/workload was changed
  by these checks. No Dashboard product deployment, data ingestion or ROI functional
  acceptance is implied by label changes.
- **Recorded:** 2026-12-13 10:38:39 CET; exact user-message time is unavailable.
