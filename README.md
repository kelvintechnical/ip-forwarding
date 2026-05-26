# Lab: Configure IP Forwarding — `/etc/sysctl.conf` and `sysctl -p`

- **Series:** linux-ops-mastery — RHCSA Firewall
- **Subjects covered:** IPv4 forwarding sysctl **`net.ipv4.ip_forward`**, runtime value under `/proc/sys/`, persistent configuration via **`/etc/sysctl.conf`** or **`/etc/sysctl.d/*.conf`**, applying with **`sysctl -p`**, interaction between forwarding and **`firewalld`** NAT labs
- **Career arcs covered:** RHCSA (EX200 — enable routing for multi-homed lab tasks), RHCE (Ansible `sysctl` module), SRE (temporary A/B tests with runtime toggles), DevOps (Kubernetes/CNI nodes — forwarding semantics), AI/MLOps (distributed training VPC routers)
- **Prerequisite:** Root shell; comfort editing config files with `vi` or `nano`; awareness that enabling forwarding has **security implications**
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 read baseline · 2–3 temporary enable + traffic reasoning · 4 persist via drop-in sysctl file · 5 edge: avoid duplicate keys · 6 capstone + revert forwarding off

---

## Objective

Control whether the Linux kernel **forwards IP packets between interfaces**. By the end of this lab you can read the current forwarding value from `/proc`, enable it temporarily for a session, persist the setting across reboots using a clean **`/etc/sysctl.d/`** drop-in, apply with **`sysctl -p`**, and remove the lab change completely.

This lab pairs directly with **masquerading** and **DNAT** labs: those features assume packets may traverse the host; **`ip_forward`** is the kernel permission gate.

> **Lab safety note:** Turning on forwarding on a laptop attached to corporate Wi-Fi can bridge unexpected traffic. Use an isolated lab VM only.

---

## Concept: Forwarding Is the Kernel's "May I Route?" Switch

A Linux host normally **drops** packets that arrive on one NIC but are destined for another network — it behaves like an **end host**. Setting **`net.ipv4.ip_forward = 1`** converts policy to: *the kernel may act as a router* when routing tables and firewall rules permit.

```
   ┌────────────┐                      ┌────────────┐
   │  LAN NIC   │    ip_forward = 0    │  LAN NIC   │
   │ 10.0.0.1   │  ─── DROP forward ─▶ │ 10.0.0.1   │
   └────────────┘                      └────────────┘

   ┌────────────┐                      ┌────────────┐
   │  LAN NIC   │    ip_forward = 1    │  WAN NIC   │
   │ 10.0.0.1   │  ─── MAY route ────▶ │ 198.51.100.1│
   └────────────┘   (+ firewall rules) └────────────┘
```

`firewalld` **does not replace** this sysctl — it filters and NATs flows **after** the kernel decides forwarding is legal.

> **Why this matters:** Exam tasks that combine **"make this machine a router"** with NAT explicitly test whether you know **`sysctl`** persistence paths, not just runtime hacks.

---

## 📜 Why Forwarding Became a Separate Knob — The Story

Early Unix routers forwarded by default — convenience for research networks. As Linux spread to laptops and multi-homed data centers, **accidental router** behavior became a security failure mode (silent lateral movement bridge).

Modern distributions ship **`net.ipv4.ip_forward = 0`**. Administrators opt in per workload: VPN concentrators, Kubernetes nodes, hypervisor bridges, lab routers. The knob moved under **`/proc/sys/net/ipv4/ip_forward`** with persistence expressed through **`sysctl`** configuration fragments.

RHCSA validates the **operator workflow**: read current value, set runtime for testing, promote to **`/etc/sysctl.d`**, **`sysctl -p`**, verify with **`sysctl net.ipv4.ip_forward`** and the proc file.

> **The point of the story:** Forwarding is not a `firewall-cmd` flag — it is **kernel routing permission**. NAT tools sit on top; they cannot fix forwarding being disabled.

---

## 👪 The Sysctl Forwarding Family — Who Lives There

### Runtime vs persistent

| Location | Behavior |
|---|---|
| `/proc/sys/net/ipv4/ip_forward` | Immediate runtime value (`1` or `0`) |
| `/etc/sysctl.conf` | Legacy global file — still valid |
| `/etc/sysctl.d/*.conf` | Preferred modular drop-ins (sorted load order) |
| `sysctl -w net.ipv4.ip_forward=1` | Ephemeral toggle via CLI |
| `sysctl -p FILE` | Apply settings from a file (default `/etc/sysctl.conf` if no path) |

### Companion IPv6 knob (awareness)

| Key | Meaning |
|---|---|
| `net.ipv6.conf.all.forwarding` | IPv6 router mode — paired study, not RHCSA core focus here |

### Verification commands

| Command | Output meaning |
|---|---|
| `sysctl net.ipv4.ip_forward` | Human `key = value` |
| `cat /proc/sys/net/ipv4/ip_forward` | Bare digit |

> **The point of the family tree:** Prefer **`/etc/sysctl.d/99-lab-ipforward.conf`** style names for teachable, grep-friendly systems — avoid appending blindly to monolithic files without comment headers.

---

## 🔬 The Anatomy of `sysctl -p /etc/sysctl.d/lab.conf` — In One Diagram

```
$ echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/90-lab-ipforward.conf
$ sudo sysctl -p /etc/sysctl.d/90-lab-ipforward.conf
  │      │       │
  │      │       └─ Apply every `key = value` line from this file immediately
  │      └─ `sysctl` userspace tool → writes sysctlfs entries under /proc/sys
  └─ sudo → CAP_SYS_ADMIN / root required for most tunables

Verify:
  cat /proc/sys/net/ipv4/ip_forward   # expect 1
```

> **Reading rule:** **`sysctl -p` without a path** reads default legacy paths — always pass the explicit file you edited in scripts to avoid surprises.

---

## 📚 IP Forwarding Reference Table

| Task | Command | Notes |
|---|---|---|
| Read runtime | `cat /proc/sys/net/ipv4/ip_forward` | `0` or `1` |
| Set runtime | `sudo sysctl -w net.ipv4.ip_forward=1` | Lost on reboot |
| Persist (drop-in) | `echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/90-lab-ipforward.conf` | One key per intent |
| Apply file | `sudo sysctl -p /etc/sysctl.d/90-lab-ipforward.conf` | Immediate |
| Read effective | `sysctl net.ipv4.ip_forward` | Confirms kernel view |
| Revert runtime | `sudo sysctl -w net.ipv4.ip_forward=0` | Pair with file removal |

> **Rule one of sysctl labs:** After editing, **always** `sysctl -p` the same file and **re-read** the proc path — typos fail silently until traffic tests.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | Classic pairing item with firewall/NAT objectives — graders check file on disk **and** effective value. |
| **RHCE candidate** | Ansible `sysctl:` with `reload: true` equivalent to `sysctl -p` semantics. |
| **SRE / Platform** | Debugging "why doesn't this VPC peer flow" starts at **`ip_forward`** and reverse-path filtering (`rp_filter`) — advanced neighbor topics. |
| **DevOps** | GitOps repo tracks sysctl fragments per role (`router`, `worker`). |
| **AI / MLOps** | Multi-NIC GPU nodes acting as temporary routers during rack migrations. |

---

## 🔧 The 6 Tasks

> Build **read → temporary enable → reason → persist drop-in → sysctl -p → dedupe edge → capstone revert**.

---

### Task 1 — Set up: record baseline forwarding value from proc and sysctl

**Purpose:** Capture the **before** state so you can prove the lab changed something and revert cleanly.

```bash
uname -r

cat /proc/sys/net/ipv4/ip_forward
sysctl net.ipv4.ip_forward
```

**Human-Readable Breakdown:** Kernel version context for your notes. Both read paths should agree (`0` on typical workstation images, sometimes `1` on router images).

**Reading it left to right:** `/proc/sys/...` is the sysctlfs backing store; `sysctl` is the friendly CLI over the same values.

**The story:** Baseline discipline — never toggle a production sysctl without knowing the starting digit.

**Expected output:**

```text
5.14.0-362.el9.x86_64

0
net.ipv4.ip_forward = 0
```

**Switches**

| Token | Meaning |
|---|---|
| `cat /proc/sys/...` | Read integer sysctl |
| `sysctl KEY` | Print `KEY = value` form |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Permission denied on `tee` later | Use `sudo` for all writes |
| File missing | Path is always present on RHEL 9 — check for typos |

---

### Task 2 — Core A: enable forwarding temporarily with `sysctl -w`

**Purpose:** Flip the kernel to router mode **without** persistence — ideal for a five-minute lab test.

```bash
sudo sysctl -w net.ipv4.ip_forward=1

cat /proc/sys/net/ipv4/ip_forward
sysctl net.ipv4.ip_forward
```

**Human-Readable Breakdown:** `-w` writes immediately. Both verification commands should now show `1`.

**Reading it left to right:** This touches only RAM-backed sysctlfs nodes — reboot resets unless duplicated in config files.

**The story:** SREs use runtime `-w` during controlled incidents, then decide whether to promote the same line to **`/etc/sysctl.d/`** in the change ticket.

**Expected output:**

```text
net.ipv4.ip_forward = 1

1
net.ipv4.ip_forward = 1
```

**Switches**

| Token | Meaning |
|---|---|
| `sysctl -w key=value` | Immediate write |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `sysctl: permission denied on key` | Missing `sudo` |
| Value returns to 0 quickly | Something else resets sysctl — investigate automation, rare |

---

### Task 3 — Core B: reason about interaction with firewall NAT (read-only)

**Purpose:** Articulate the **layering model** — forwarding permission vs `firewalld` policy — without changing extra files yet.

```bash
sudo firewall-cmd --state

sudo firewall-cmd --list-all | head -n 20
```

**Human-Readable Breakdown:** Confirm `firewalld` running. Skim top of `--list-all` for default zone forward policy context (exact lines vary).

**Reading it left to right:** Even with **`ip_forward=1`**, `firewalld` may still **reject** forwarded traffic unless its forward policy and direct rules allow the flow — both layers must align in advanced routers. RHCSA keeps them separate questions.

**The story:** Interview answer: *"First sysctl, then firewall forward policy, then NAT/masquerade."*

**Expected output:**

```text
running

public (active)
  target: default
  ...
```

**Switches**

| Token | Meaning |
|---|---|
| `--state` | Prints `running` or `not running` |
| `--list-all` | Zone summary |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `not running` | Optional for this lab — forwarding sysctl still works, but NAT labs need `firewalld` |

---

### Task 4 — Persistence: create `/etc/sysctl.d/90-lab-ipforward.conf` and apply

**Purpose:** Promote the runtime `1` to a **reboot-safe** drop-in file and apply with **`sysctl -p`**.

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/90-lab-ipforward.conf
cat /etc/sysctl.d/90-lab-ipforward.conf

sudo sysctl -p /etc/sysctl.d/90-lab-ipforward.conf

sysctl net.ipv4.ip_forward
```

**Human-Readable Breakdown:** `tee` writes the file as root. `sysctl -p` applies that single line immediately (redundant if already `1`, but proves the file parses). Final `sysctl` read confirms effective state.

**Reading it left to right:** Drop-in naming `90-` is arbitrary but sorts predictably; some sites reserve `ZZ-` for overrides — consistency matters more than the number.

**The story:** EX200 frequently checks **`/etc/sysctl.d`** fragments because they merge cleanly in Git and Ansible roles.

**Expected output:**

```text
net.ipv4.ip_forward = 1
net.ipv4.ip_forward = 1
net.ipv4.ip_forward = 1
```

**Switches**

| Token | Meaning |
|---|---|
| `tee FILE` | Write stdin to file (here combined with sudo) |
| `sysctl -p FILE` | Apply sysctl settings from `FILE` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `sysctl: cannot stat /etc/sysctl.d/...` | Path typo |
| `Unknown key` | Typo in variable name |
| Value stays 0 | Another file later alphabetically sets `0` — see Task 5 |

---

### Task 5 — Edge case: detect conflicting duplicate definitions

**Purpose:** Learn that **last writer wins** during sysctl aggregation — duplicate keys cause confusing behavior.

```bash
grep -Rin 'net.ipv4.ip_forward' /etc/sysctl.conf /etc/sysctl.d 2>/dev/null
```

**Human-Readable Breakdown:** Recursive grep shows if legacy `/etc/sysctl.conf` still contains the same key. If you find both `0` and `1` definitions, know which filename sorts later.

**Reading it left to right:** `grep -R` walks directories; `-n` prints line numbers; `-i` case-insensitive optional (not used here).

**The story:** Real-world outages: two Ansible roles each wrote the same sysctl opposite ways — forwarding flickered at boot depending on load order.

**Expected output:**

```text
/etc/sysctl.d/90-lab-ipforward.conf:1:net.ipv4.ip_forward = 1
```

**Switches**

| Token | Meaning |
|---|---|
| `grep -R` | Recursive search |
| `-n` | Line numbers |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Multiple conflicting lines | Delete or comment duplicates — keep **one authoritative** file for the lab |

---

### Task 6 — Capstone + cleanup: prove persistence path, then remove lab file and disable forwarding

**Purpose:** Simulate exam verification — effective value is `1` while the file exists — then **fully revert** the lab system to **`ip_forward=0`**.

```bash
sysctl net.ipv4.ip_forward

sudo rm -f /etc/sysctl.d/90-lab-ipforward.conf

sudo sysctl -w net.ipv4.ip_forward=0

cat /proc/sys/net/ipv4/ip_forward
grep -Rin 'net.ipv4.ip_forward' /etc/sysctl.d 2>/dev/null || echo "no lab sysctl drop-in remains"
```

**Human-Readable Breakdown:** Show `1` before removal (if you already removed in a prior attempt, re-create file briefly for learning). Delete drop-in. Set runtime `0`. Confirm proc reads `0` and grep finds no lab line.

**The story:** Cleanup is graded professionalism — forwarding left on accidentally bridges lab VLANs into unexpected paths.

**Expected output:**

```text
net.ipv4.ip_forward = 1
net.ipv4.ip_forward = 0
0
no lab sysctl drop-in remains
```

**Cleanup**

```bash
sudo rm -f /etc/sysctl.d/90-lab-ipforward.conf
sudo sysctl -w net.ipv4.ip_forward=0
```

**Switches**

| Token | Meaning |
|---|---|
| `rm -f` | Remove without prompt |
| `grep ... || echo` | Friendly message when no matches |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Still `1` after cleanup | Another sysctl file still sets `1` — repeat Task 5 search across `/etc` |

---

## 🔍 Forwarding Decision Guide

```
Need routed flows through a Linux box?
  │
  ├── Is this actually a router design (two L3 hops)?
  │       └── if NO → do not enable forwarding "just because"
  │
  ├── Temporary test?
  │       └── `sysctl -w net.ipv4.ip_forward=1`
  │
  └── Persistent enable?
          ├── create `/etc/sysctl.d/*.conf` line
          ├── `sysctl -p` that file
          └── verify `/proc/sys/net/ipv4/ip_forward` + `grep -R` for conflicts
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Baseline `/proc/sys/net/ipv4/ip_forward` and `sysctl` readout
- [ ] 02 Temporary `sysctl -w ...=1` + verify
- [ ] 03 Explain layering with `firewall-cmd --state` / `--list-all` skim
- [ ] 04 Drop-in file in `/etc/sysctl.d` + `sysctl -p` + verify
- [ ] 05 `grep -Rin` hunt for duplicate definitions
- [ ] 06 Remove drop-in, set `=0`, confirm no lab fragments remain

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Edited file, no `sysctl -p` | Reboot-only activation confusion | Always apply explicitly in lab notes |
| Duplicate keys | Value wrong after boot | Consolidate to one file |
| Used `/proc` echo without persistence | Works until reboot | Add sysctl drop-in |
| Wrong variable name | `Unknown key` | Copy exact `net.ipv4.ip_forward` |
| Left forwarding on | Unexpected bridging | Task 6 cleanup |
| Confused with `firewalld` forward policy | Traffic still blocked | Advanced forward rule lab |
| Typo in `tee` heredoc | Empty file | `cat` the file to verify |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize the pair: **`/etc/sysctl.d/*.conf` + `sysctl -p PATH` + proc verification**.

**RHCE candidate**
- Compare to Ansible `sysctl` module: **`name`**, **`value`**, **`sysctl_file`**, **`reload`**.

**SRE / Platform interview**
- Mention **`rp_filter`** and asymmetric routing only as advanced follow-on after forwarding is correct.

**DevOps**
- Store sysctl snippets next to firewall playbooks — routers need both changed together.

**AI / MLOps**
- Temporary multi-homed data shuffle nodes should **revert** forwarding after migration — automate cleanup.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| IP masquerading | SNAT typically requires forwarding enabled |
| Port forwarding (DNAT) | Inbound redirects traverse forwarding paths |
| Rich rules | Filter forwarded flows per source |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
