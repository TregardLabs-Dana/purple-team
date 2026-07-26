# Threat Intel Analysis: ClickFix → Matanbuchus 3.0 → AstarionRAT Intrusion

**Source:** https://www.huntress.com/blog/clickfix-matanbuchus-astarionrat-analysis
**Report date:** February 2026 intrusion, published by Huntress
**Summary:** ClickFix social-engineering lure leads a victim to run a mixed-case `msiexec.exe` remote install, which drops a DLL-sideloaded Matanbuchus 3.0 loader. Matanbuchus stages a second DLL-sideloading package (`java.exe` + malicious `jli.dll`) that unhooks EDR, runs an embedded Lua interpreter, and reflectively loads a previously undocumented custom RAT ("AstarionRAT"). The operator then hands-on-keyboard pivots via RDP/PsExec toward a Backup DC and a DC, creating rogue admin accounts, within 40 minutes of returning to the keyboard. Operation was disrupted before reaching the primary DC. Medium-confidence assessment: pre-ransomware/exfil staging.

## Extracted TTPs

| Technique | ID | Confidence | Priority |
|-----------|-----|------------|----------|
| Malicious Copy and Paste (ClickFix) | T1204.004 | High | Simulate |
| System Binary Proxy Execution: Msiexec | T1218.007 | High | Simulate |
| Masquerading: Match Legit Name/Location | T1036.005 | High | Simulate |
| Acquire Infrastructure: Domains (impersonation) | T1583.001 | Medium | Skip (intel-only, no lab equivalent) |
| Obfuscated Files or Information (packing/junk code) | T1027 | High | Simulate |
| Deobfuscate/Decode Files (ChaCha20/XOR/RC4 payloads) | T1140 | High | Skip (covered by T1027 telemetry) |
| DLL Side-Loading (core.exe→SystemStatus.dll, java.exe→jli.dll) | T1574.002 | High | Simulate (nearest available test) |
| Impair Defenses: Unhook EDR (.text unhooking via KnownDlls) | T1562.001 | High | Simulate (T1562.001 retired by MITRE 14-Apr-2026, superseded by standalone **T1685** "Disable or Modify Tools" — Atomic tests now exist) |
| Security Software Discovery | T1518.001 | High | Simulate |
| Reflective Code Loading (Lua-driven shellcode loader) | T1620 | High | Simulate (caution: pulls real WinPwn/Mimikatz) |
| Process Injection (Heaven's Gate / direct syscalls) | T1055 | Medium | Simulate |
| Native API (direct Nt* calls, syscall-level evasion) | T1106 | Medium | Skip (implicit in T1055 test) |
| Dynamic API Resolution (hash-based import resolution) | T1027.007 | Medium | Skip (packing-internal, not independently observable) |
| Encrypted Channel: Symmetric Crypto (ChaCha20/RC4 C2) | T1573.001 | Medium | Skip (crypto-internal, validate via T1071.001 instead) |
| Application Layer Protocol: Web Protocols (HTTP/S C2) | T1071.001 | High | Simulate |
| Proxy (SOCKS5 implant module) | T1090 | Medium | Simulate (nearest available: portproxy) |
| Scheduled Task ("Application Maintenance") | T1053.005 | High | Simulate |
| System Services: Service Execution (`sc start AppMgmt`) | T1569.002 | High | Simulate |
| Remote System Discovery (`nltest /dclist`) | T1018 | High | Simulate |
| Permission Groups Discovery: Domain (`net groups "Domain Admins" /domain`) | T1069.002 | High | Simulate |
| Network Service Discovery (port scanning) | T1046 | Medium | Simulate |
| Create Account: Local Account (`net user ... /add`) | T1136.001 | High | Simulate |
| Account Manipulation: Additional Local/Domain Groups | T1098.007 | High | Simulate (manual, no Atomic test exists) |
| Remote Services: RDP | T1021.001 | High | Simulate |
| Remote Services: SMB/Admin Shares (PsExec) | T1021.002 | High | Simulate |
| Lateral Tool Transfer | T1570 | Medium | Simulate (substitute test) |
| Valid Accounts (compromised service account reuse) | T1078 | High | Simulate (implicit in T1021.001/.002 runs) |
| Data Encrypted for Impact (suspected ransomware objective) | T1486 | Low (assessed, not observed) | Skip — do not detonate in lab |
| Exfiltration Over Web Service | T1567 | Low (assessed, not observed) | Skip — not observed, speculative |

## Simulation Plan

Lab topology: **DC** (Domain Controller), **Win11v** (workstation, Sysmon-instrumented), **Splunk** (validation). All lateral-movement tests use a **dedicated disposable lab account** — never real domain admin credentials.

### Phase 1: Initial Access & Execution (Win11v)
- **T1204.004** — `Invoke-AtomicTest T1204.004 -TestNumbers 1` (manual Win+R paste-and-run; point the payload URL at a benign lab stand-in for the Matanbuchus stage-1 downloader)
- **T1218.007** — `Invoke-AtomicTest T1218.007 -TestNumbers 11` (Msiexec remote MSI install with `/q`)
- **T1036.005** — `Invoke-AtomicTest T1036.005 -TestNumbers 2` (masquerade as built-in system binary)
- **T1027** — `Invoke-AtomicTest T1027 -TestNumbers 2` and `-TestNumbers 7` (base64/obfuscated PowerShell, stands in for loader string/junk-code obfuscation)

### Phase 2: Loader → RAT Behaviors (Win11v)
- **T1574.002** — no direct Atomic test exists; run **T1574.001 Test #1** (DLL search-order hijack via Notepad++ GUP.exe) as nearest substitute, and document the gap
- **T1620** — `Invoke-AtomicTest T1620 -TestNumbers 1` (reflective load — pulls real WinPwn/Mimikatz from GitHub; run on Win11v only, expect AMSI/Defender to intercept, treat the block itself as valid telemetry)
- **T1055** — `Invoke-AtomicTest T1055 -TestNumbers 3` (Section View Injection into Notepad)

### Phase 3: Defense Evasion & Discovery (Win11v)
- **T1562.001 → T1685** — MITRE retired T1562.001 as a standalone technique (14-Apr-2026) and folded this behavior into new technique **T1685 "Disable or Modify Tools"**; Atomic Red Team's `atomics/T1562.001/` folder no longer exists in the live repo (confirmed via GitHub API — zero `T1562*` paths remain) and has been replaced by `atomics/T1685/`. Use `Invoke-AtomicTest T1685 -TestNumbers 26` ("Tamper with Windows Defender Evade Scanning -Folder", `Add-MpPreference -ExclusionPath`) — closest match to the previously-planned manual step. Alternatives in the same test set: `-TestNumbers 27` (-ExclusionExtension), `-TestNumbers 28` (-ExclusionProcess), `-TestNumbers 40` (WMIC variant), `-TestNumbers 21/51/52` (registry-based Defender disable). Cleanup: `Invoke-AtomicTest T1685 -TestNumbers 26 -Cleanup`.
- **T1518.001** — `Invoke-AtomicTest T1518.001 -TestNumbers 9` (Defender enumeration) and `-TestNumbers 11` (exclusion enumeration via wmic)

### Phase 4: Local Persistence (Win11v)
- **T1053.005** — `Invoke-AtomicTest T1053.005 -TestNumbers 2` (scheduled task, mirrors "Application Maintenance")
- **T1569.002** — `Invoke-AtomicTest T1569.002 -TestNumbers 1` (`sc create`/`sc start`, mirrors `sc start AppMgmt`)

### Phase 5: Domain Recon (Win11v)
- **T1018** — `Invoke-AtomicTest T1018 -TestNumbers 3` (`nltest /dclist`)
- **T1069.002** — `Invoke-AtomicTest T1069.002 -TestNumbers 3` (`net group "Domain Admins" /domain`)
- **T1046** — `Invoke-AtomicTest T1046 -TestNumbers 10` (pure-PowerShell subnet port scan toward DC)

### Phase 6: Lateral Movement & AD Abuse (Win11v → DC)
- **T1136.001** — `Invoke-AtomicTest T1136.001 -TestNumbers 8` (create local admin user, mirrors `DefaultService` account creation)
- **T1098.007** — no Atomic test exists; manual, DC-side, disposable test account only: `Add-ADGroupMember -Identity "Domain Admins" -Members <lab_test_user>`
- **T1021.001** — `Invoke-AtomicTest T1021.001 -TestNumbers 1` (RDP to Domain Controller — purpose-built for this exact topology)
- **T1021.002** — `Invoke-AtomicTest T1021.002 -TestNumbers 1` (map admin share) then `-TestNumbers 3` (PsExec copy+execute) — mirrors the `psexec.exe -accepteula -s -d` pattern from the report
- **T1569.002 (remote leg)** — `Invoke-AtomicTest T1569.002 -TestNumbers 2` (PsExec remote command execution)
- **T1570** — DC confirmed not Server 2022 Datacenter/SMB-over-QUIC, so use substitute: extend T1021.002 admin-share mapping with manual `copy` of a benign tool binary to `\\DC\C$\Windows\Temp\`

### Phase 7: Command & Control (Win11v)
- **T1071.001** — `Invoke-AtomicTest T1071.001 -TestNumbers 1` (malicious User-Agent beaconing via PowerShell, stands in for the "Edge/18.19045" spoofed UA)
- **T1090** — no true SOCKS5 test exists; nearest substitute `Invoke-AtomicTest T1090.001 -TestNumbers 3` (portproxy reg key, static port-forward not dynamic SOCKS5 — note limitation)

**Recommended run order:** Phase 1 → 2 → 3 → 4 → 5 → 6 → 7 (matches the report's actual kill chain and dependency order — persistence and evasion must land before recon/lateral movement will make sense in the resulting Splunk timeline).

Run `Invoke-AtomicTest <TechID> -TestNumbers <N> -GetPrereqs` before first execution of any test needing staged binaries (T1574.001, T1569.002#2/#3, T1021.002#3).

## Infrastructure Requirements

- Dedicated disposable lab account with local admin on Win11v and rights on the DC (never a real domain admin credential) — needed for T1021.001, T1021.002, T1569.002#2, T1098.007
- PsExec (Sysinternals) staged on Win11v — needed for T1021.002#3, T1569.002#2 (`-GetPrereqs` will fetch)
- Outbound GitHub access from Win11v for default Atomic payloads (T1204.004, T1218.007, T1574.001, T1620) — or host benign stand-ins on a local lab web server instead
- T1620 will very likely trigger AMSI/Defender before completing since it pulls real WinPwn/Mimikatz — decide in advance whether to scope a temporary, documented exclusion for the test folder or accept the block as the observed telemetry
- Confirm DC OS edition before attempting native T1570 tests (require Server 2022 Datacenter + SMB-over-QUIC) — use the manual substitute otherwise

## Detection Opportunities

- **Sysmon 1** process-chain anomalies: `msiexec.exe` with mixed-case binary name and `/q` remote package; PowerShell with `-enc`; `RunDialog`→shell parent chains
- **Sysmon 7** (ImageLoad): DLL loaded from a non-standard/unsigned path alongside a legitimately signed EXE — core DLL side-loading signature
- **Sysmon 8/10**: CreateRemoteThread / ProcessAccess events from reflective loading and process injection
- **Windows Defender Operational 5007/5010/5012**: exclusion/config changes (mirrors the operator's failed post-quarantine Defender-exclusion attempt)
- **Security 4698**: scheduled task creation ("Application Maintenance" equivalent)
- **Security 7045**: new service install (`PSEXESVC` — key signal for PsExec-based lateral movement to DC/Backup DC)
- **Security 4720/4722/4732/4728**: local/domain account creation and group membership changes — directly mirrors `DefaultService` account creation and the `Administradores`/Administrators group-add pattern
- **Security 4624 Logon Type 10 (RemoteInteractive)**: RDP logons to DC using a non-standard/service account
- **Security 5140/5145**: ADMIN$/C$ share access from workstation to DC — precedes PsExec service installs
- **Sysmon 3/22**: outbound C2 beacon connections and DNS lookups to newly-registered or unusual domains — watch for the "Edge/18.19045" outdated User-Agent as a beacon-profile anomaly
- **Splunk correlation opportunity**: chain `nltest /dclist` → `net group "Domain Admins" /domain` → new local account → PsExec service install → RDP Logon Type 10 to DC, all within a short time window (the report observed ~40 minutes end-to-end) — this sequence is a strong pre-ransomware/lateral-movement detection rule candidate.

## Coverage Gaps Identified

Re-verified against the live redcanaryco/atomic-red-team repo on 2026-07-24 (see re-verification note below). Still no current Atomic Red Team test exists for: **T1574.002** (true DLL side-loading, as opposed to search-order hijacking), **T1098.007** (additional group membership), and true dynamic **T1090 SOCKS5 proxying**. Each has a documented manual procedure or nearest substitute above; consider these first candidates for custom Atomic test authoring if this campaign gets prioritized for repeat validation.

**T1562.001 is no longer a gap** — MITRE retired T1562.001 as a standalone technique (14-Apr-2026), replaced by new technique **T1685 "Disable or Modify Tools"**, which now has 77 Atomic tests including direct `Add-MpPreference`-based exclusion tests (see Phase 3 above). Simulation Plan updated accordingly.

### Re-verification note (2026-07-24)
All 21 "Simulate"-priority techniques and all 4 originally-claimed coverage gaps were re-checked against the live GitHub repo (not memory). Only finding: the T1562.001 retirement/T1685 migration above. All other test numbers, names, and commands (T1204.004#1, T1218.007#11, T1036.005#2, T1027#2/#7, T1574.001#1 substitute, T1620#1, T1055#3, T1518.001#9/#11, T1053.005#2, T1569.002#1/#2, T1018#3, T1069.002#3, T1046#10, T1136.001#8, T1021.001#1, T1021.002#1/#3, T1071.001#1, T1090.001#3 substitute, T1570 manual substitute, T1078 implicit) confirmed unchanged and current as of this date.
