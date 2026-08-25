# EtherCAT EPICS 7 and Rocky Linux 9 Migration Plan

## Feasibility

The migration appears possible, but the IOC repository changes alone are not
sufficient. The IOC application is mostly converted to EPICS 7. The critical
path is a maintained port of the legacy Diamond ecAsyn module, a compatible IgH
EtherCAT stack for the exact production Rocky Linux 9 kernel, and reconciliation
of the configured EtherCAT chain with the IOC records.

Acceptance will target the existing MFX attenuator. Initial hardware
commissioning will suppress output restoration and begin from an approved safe
output state.

## Current State

Completed or mostly completed in the IOC repository

- EPICS Base is set to `R7.0.3.1-2.0`.
- The IOC target is `rhel9-x86_64`.
- EPICS 7 versions of autosave, iocAdmin, and asyn are selected.
- The IOC executable is a Linux soft IOC.
- The IOC uses `asSupport.dbd` and the current autosave status macro.
- Host configuration, scanner startup, architecture, requirements, and safety
  documentation have been added.
- `DB += filter.db` is valid. EPICS build rules generate it from
  `filter.template` and `filter.substitutions`.

Known blockers and inconsistencies

1. `configure/RELEASE` points `ECASYN` at the ignored local
   `.vscode/ethercat/current` tree rather than a released EPICS 7 module.
2. The local Diamond ecAsyn source still targets EPICS 3.14, asyn R4.23,
   Python 2, and RHEL 5 EtherLab paths. It requires a real module port rather
   than simple relinking.
3. Rocky Linux 9 IgH EtherCAT kernel modules and userspace support are not
   available for the production host's exact kernel.
4. `etc/scanner.xml` is empty and must be generated with the same ecAsyn release
   used to build and run the IOC.
5. `etc/chain.xml` declares `EP2339`, `EP3174`, and `EP4174` devices with ports
   such as `DIGITALINOUT0`. The IOC boot file loads `EP2816` and `EP1008`
   templates using `SOLENOIDS0` and `LIMS0` through `LIMS2`. Both configurations
   cannot describe the same scanner ports.
6. The EDM launcher uses `PV=MFX:ATT:01`, while the IOC uses
   `PV=MFX:DG2:MPA`.

## Phase 1 — Capture Production Facts

### 1. Establish a pre-migration baseline

Before changing production behavior, capture

- The complete existing PV list, record types, enum strings, alarms, and values.
- Active autosave request files and save files.
- Working EPICS 3.14 IOC and scanner boot logs.
- Scanner command line, socket path, and cycle period.
- IOC release, ecAsyn source revision, IgH release, and host configuration.
- EDM, archiver, sequencer, automation, and other clients that depend on the
  existing `MFX:DG2:MPA` PV API.

### 2. Obtain a read-only production hardware inventory

This inventory blocks final scanner configuration. Record

- Production host name and exact Rocky Linux 9 kernel.
- Dedicated EtherCAT NIC name, MAC address, chipset, driver, and IP needs.
- Whether NetworkManager manages the interface.
- Output from approved read-only EtherCAT master, slave, and PDO inspection.
- Physical terminal order, models, revisions, and cabling.
- Solenoid output channels and IN/OUT limit channels for all 11 filters.
- Active polarity and the unpowered physical state.

### 3. Resolve the EtherCAT configuration contradiction

Use the production bus scan and verified wiring map as authoritative. Reconcile
all of the following together

- `etc/chain.xml`
- EtherCAT device template loads in `iocBoot/ioc-mfx-attenuator/st.cmd`
- Port names passed to the IOC
- `attenuatorApp/Db/filter.substitutions`

Device type, revision, physical position, port name, output channel, and limit
channels must agree before any output test.

### 4. Approve commissioning safety behavior

Define and approve

- The de-energized state and expected filter behavior.
- Behavior when both limits or neither limit is asserted.
- Command timeout and fault behavior.
- Behavior after scanner, EtherCAT link, or IOC communication loss.
- How initial testing prevents stale autosave data from energizing outputs.

## Phase 2 — Port and Package External Dependencies

Work on the IgH stack and ecAsyn can proceed in parallel after the production
kernel and NIC are known.

### 5. Port the IgH EtherCAT master

- Select and record a supported IgH source version.
- Verify its ECRT userspace API and ABI against the scanner source.
- Build the required master and NIC modules for the exact production kernel.
- Package kernel modules, headers, userspace library, command-line tools,
  service configuration, udev rules, and permissions.
- Define ownership and a repeatable rebuild procedure for kernel updates.
- Have the infrastructure or host owner perform privileged installation and NIC
  configuration. Keep the IOC unprivileged.

### 6. Create a maintained ecAsyn project and release

Do not use `.vscode/ethercat/current` as the production module installation.
Use it only as legacy source input.

- Move the source to a maintained, versioned module repository.
- Preserve Diamond and EPICS Open License notices and source provenance.
- Remove embedded RHEL 5, AFS, user-home, and EPICS 3.14 paths.
- Configure EPICS Base `R7.0.3.1-2.0`, asyn `R4.42-1.0.0`, libxml2, the
  selected IgH release, and `rhel9-x86_64`.
- Build and release `ecAsyn`, `scannerlib`, `rtutils`, database templates, the
  scanner, and chain-expansion tools as one compatible module.

### 7. Port and audit the native ecAsyn components

For `ethercatApp/src/ecAsyn.cpp`

- Audit `asynPortDriver` construction and `createParam()` calls.
- Audit read/write callbacks, interrupts, IOC shell registration, shutdown, and
  reconnect behavior.
- Check integer widths, binary structure assumptions, and compiler warnings.

For `ethercatApp/scannerSrc/scanner.c` and its message definitions

- Audit all `ecrt.h` calls against the selected IgH release.
- Verify PDO registration, offsets, state transitions, and process-data layout.
- Verify scanner timing and thread priority behavior on Rocky Linux 9.
- Preserve and test the binary scanner-to-IOC message contract.
- Handle malformed configuration, unsupported devices, master failure, socket
  collision, reconnect, and clean shutdown with actionable errors.

For `ethercatApp/rtutilsSrc`

- Audit POSIX threads, scheduling, queues, and Unix sockets on Rocky Linux 9.
- Verify behavior when real-time privileges are unavailable.

### 8. Port all configuration tooling to Python 3

- Convert `expandChain.py` and every imported builder module.
- Do not limit the conversion to the top-level Python 2 print syntax.
- Determine whether a supported Python 3 libxml2 binding is available.
- If necessary, move to a maintained XML library while preserving generated XML
  semantics.
- Add deterministic fixtures for every production device and revision.
- Compare generated PDO mappings with reviewed expected output.

### 9. Add ecAsyn offline tests

- Build with warnings visible.
- Verify dynamic dependencies resolve only to the intended EPICS 7, asyn,
  libxml2, and IgH releases.
- Exercise the existing scanner simulation mode with a test IOC and temporary
  Unix socket.
- Test reads, writes, reconnect, scanner restart, IOC restart, malformed input,
  socket collisions, and clean shutdown.
- Treat successful compilation as necessary but not sufficient. PDO mapping and
  timing still require hardware verification.

## Phase 3 — Integrate ecAsyn into the IOC

### 10. Select the released dependency

Replace the hard-coded local `ECASYN` path in `configure/RELEASE` with the
approved shared, versioned EPICS 7 ecAsyn release. Retain validation checks.
Ensure the following all come from the same release

- Headers and libraries
- Database templates
- Scanner executable
- Chain expansion script and device XML descriptions

### 11. Generate and review `scanner.xml`

- Correct `etc/chain.xml` from the verified production inventory.
- Generate `etc/scanner.xml` using the released Python 3 tool.
- Do not accept an empty or hand-edited generated file.
- Review device order, product and revision IDs, port names, PDO offsets, and
  output mappings against the bus inventory and wiring map.
- Decide whether the generated file is installed as a build product or generated
  by the release process.

### 12. Reconcile IOC records and preserve the operator API

- Keep existing filter PV names unless baseline evidence and client-owner
  approval require a change.
- Verify all 11 output mappings and both limits for every filter.
- Add required alarms, timeouts, and interlocks at the IOC/database layer rather
  than relying on EDM.
- Preserve `DB += filter.db` and its implicit EPICS generation rule.

### 13. Harden startup ownership and ordering

Supply verified values through managed host configuration rather than embedded
assumptions

- NIC, MAC address, and IP requirements
- IgH driver and ecAsyn release locations
- Working directory, socket path, logs, and permissions
- Host driver/NIC startup owner
- Scanner procServ owner and duplicate-instance prevention
- Scanner readiness check before IOC startup
- IOC procServ and iocmanager startup order
- Restart and rollback ownership

### 14. Prepare a safe commissioning boot

- Disable restoration of output channel values for initial hardware boots.
- Preserve the current production save file separately.
- Prevent commissioning tests from overwriting the production save file.
- Continue IOC admin and autosave status monitoring where safe.
- Re-enable output persistence only after output mapping, limit polarity, safe
  state, and restart behavior are approved.

### 15. Correct operator integration

- Resolve `MFX:ATT:01` versus `MFX:DG2:MPA` using the production baseline.
- Verify EDM controls, labels, status, and access security.
- Verify archiver and automation subscriptions against the preserved PV API.

## Phase 4 — Build and Offline Acceptance

The IOC must be built through the normal release process on `psbuild-rocky9`.

### 16. Validate build products

- Build the released ecAsyn module first and then the IOC.
- Verify all products target `rhel9-x86_64`.
- Verify the IOC binary, DBD, databases, autosave requests, archive files, boot
  files, and non-empty scanner configuration.
- Check that runtime linkage contains no EPICS 3.14 or RHEL 5 paths.

### 17. Run simulated IOC acceptance

Where ecAsyn simulation permits

- Start the scanner on a temporary Unix socket.
- Boot the IOC against the simulated scanner.
- Confirm all databases load with no duplicate or undefined records.
- Confirm every expected scanner port connects.
- Verify IOC admin records and the intended commissioning autosave policy.
- Compare PV names, record types, enums, and alarms with the production baseline.

## Phase 5 — Controlled MFX Hardware Commissioning

### 18. Schedule and prepare the test

Use an approved maintenance window with MFX operations, controls, and the host
owner. Before testing, define

- Stop conditions
- Physical observation and communication responsibilities
- Emergency de-energization procedure
- Rollback to the EPICS 3.14 IOC and previous host setup

### 19. Validate the host and bus without commanding outputs

Confirm

- Exact kernel and module match
- Correct dedicated NIC and MAC address
- `/dev/EtherCAT0` permissions
- Expected slave count, order, models, and revisions
- Stable scanner cycle and transition to OP
- Scanner socket creation and absence of state or packet errors

### 20. Start the IOC with output restoration disabled

- Start through iocmanager.
- Inspect scanner and procServ logs.
- Verify IOC-to-scanner connectivity and master/slave status.
- Verify all limit inputs, polarities, alarms, and disconnected-state behavior.
- Do not issue a motion command until the status-only gate passes.

### 21. Test one filter at a time

Under direct physical observation, verify for filters 01 through 11

- Only the intended output channel energizes.
- The requested direction matches physical motion.
- IN and OUT limit transitions are correct and mutually consistent.
- Completion, timeout, and fault behavior are correct.
- No unrelated filter or output moves.

Stop immediately on any mapping, polarity, or state disagreement.

### 22. Test restart and failure behavior

Test the approved cases for

- IOC restart
- Scanner restart
- Host restart
- Scanner socket loss
- EtherCAT link loss
- Device or master state loss

No case may produce unintended motion. Faults must produce actionable IOC
status and alarms.

### 23. Re-enable approved autosave behavior

After controls and safety approval

- Select exactly which semantic settings or output records may persist.
- Start from a known test state.
- Restart in the approved order.
- Verify restoration does not create an unintended pulse or movement.

### 24. Complete operational acceptance

- Compare final PV names, types, enums, and alarms with the baseline.
- Verify EDM, archiver, IOC admin, logs, and operator procedures.
- Monitor scanner timing and errors during an agreed observation period.
- Obtain operations acceptance while rollback remains available.

## Phase 6 — Release and Maintenance

### 25. Publish dependencies

Publish versioned ecAsyn and IgH artifacts with

- Source revisions and licenses
- Supported EPICS, asyn, Rocky kernel, and NIC matrix
- Build and installation procedures
- Test evidence
- Kernel-update and rebuild ownership

### 26. Update IOC documentation together

Update `docs/architecture.md`, `docs/requirements.md`,
`docs/implementation_status.md`, and `docs/safety_controls.md` with

- Final physical chain and channel-to-PV map
- Final startup architecture and ownership
- Safe-state and autosave decisions
- Dependency releases
- Commissioning and failure-test evidence
- Known gaps and rollback information

Do not mark hardware migration complete until all 11 filters and required
failure/restart cases pass.

## Verification Matrix

1. Dependency evidence
   - Record exact EPICS Base, asyn, ecAsyn, IgH, Rocky kernel, NIC driver,
     compiler, Python, and libxml2 versions.
2. Generator tests
   - Validate deterministic output and PDO mappings for all production devices.
3. ecAsyn simulation
   - Verify reads, writes, reconnects, restart, and diagnostics.
4. IOC build
   - Verify all required `rhel9-x86_64` products and no legacy runtime paths.
5. PV compatibility
   - Diff names, record types, enums, alarms, access, and archived channels.
6. Hardware read-only gate
   - Require exact slave inventory, OP state, stable timing, and correct inputs.
7. Motion matrix
   - Record output, physical motion, limits, completion, and faults for every
     filter.
8. Failure matrix
   - Verify IOC, scanner, link, and host failure cases are motion-safe.
9. Autosave gate
   - First prove no restoration, then separately approve and test restoration.
10. Operational acceptance
    - Verify iocmanager, procServ, logs, EDM, archiver, rollback, and sign-off.

## Missing Pieces and Required Information

1. Production host name and exact Rocky Linux 9 kernel.
2. Dedicated EtherCAT NIC, MAC, IP, driver, and NetworkManager configuration.
3. Current production bus scan and physical terminal inventory.
4. Verified output and limit wiring, polarity, and unpowered state.
5. Exact legacy ecAsyn revision, provenance, and working IgH version.
6. Selected supported IgH release and kernel rebuild policy.
7. Rocky Linux 9 build prerequisites, including libxml2 development files and a
   supported Python 3 XML solution.
8. Approved safe output state, timeout behavior, fault rules, and scanner-loss
   behavior.
9. Baseline PV, client, archiver, and autosave dependencies.
10. Owners for privileged host setup, ecAsyn maintenance, commissioning, safety
    approval, production acceptance, and rollback.

## Decisions

- The migration is feasible but conditional. The IOC application is mostly
  converted; ecAsyn and IgH are not.
- Scope includes a full maintained Diamond ecAsyn port.
- The existing MFX attenuator is the final acceptance target.
- A fresh read-only bus inventory and wiring map are blocking inputs.
- Initial commissioning disables output autosave restoration.
- Existing operator PV names are preserved unless evidence and client-owner
  approval justify a change.
- Kernel modules, NIC configuration, and other privileged operations stay
  outside the IOC.
- `DB += filter.db` is not a migration defect.
