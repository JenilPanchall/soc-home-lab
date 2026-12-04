# Phase 2 — Ubuntu Server Deployment and SSH Hardening

**Project:** SOC Home Lab with Splunk & Microsoft Sentinel  
**Progress checkpoint:** 2026-12-03  
**Status:** Ubuntu infrastructure operational; Splunk deployment pending

## 1. Objective

Deploy and prepare a dedicated Linux server to host Splunk Enterprise in a local SOC lab. Establish reliable networking, sufficient storage, secure remote administration, and a documented troubleshooting baseline before installing the SIEM.

## 2. Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 Home |
| Host processor | AMD Ryzen 7 4800H |
| Host RAM | Approximately 16 GB |
| Hypervisor | Oracle VirtualBox 7.2.22 (r175245) |
| VM name | `SOC-SIEM` |
| Guest OS | Ubuntu Server 24.04.5 LTS (x86_64) |
| Observed kernel | `6.8.0-151-generic` |
| Hostname | `soc-siem` |
| Administrative user | `socadmin` |
| VM resources | 2 vCPUs, 4 GB RAM |
| Virtual disk | 50 GB dynamically allocated VDI on SSD |
| Storage constraint | Maintain at least 20 GB free on the host SSD |

VirtualBox replaced the original VMware Workstation approach after VMware networking drivers and dependent services failed. The project repository structure and overall SOC objectives were retained.

## 3. Network architecture

```mermaid
flowchart TD
    H[Windows host / SSH client]
    N[VirtualBox NAT Network: SOC-Lab-NAT]
    U[Ubuntu Server: soc-siem]
    I[Internet]
    W[Windows endpoint - planned]
    K[Kali Linux - planned]
    H -->|127.0.0.1:2222 TCP forwarding| N
    N -->|10.10.10.10:22| U
    N -->|Outbound NAT| I
    N --- W
    N --- K
```

| Network setting | Value |
|---|---|
| Attachment mode | NAT Network |
| Network name | `SOC-Lab-NAT` |
| IPv4 subnet | `10.10.10.0/24` |
| Default gateway | `10.10.10.1` |
| DHCP server | `10.10.10.2` |
| DHCP pool | `10.10.10.3`–`10.10.10.254` |
| Ubuntu interface | `enp0s3` |
| Ubuntu reserved IPv4 | `10.10.10.10/24` |
| DNS resolvers | `1.1.1.1`, `1.0.0.1` |
| VirtualBox IPv6 routing | Disabled |
| Promiscuous mode | Deny |

NAT Network was selected to support VM-to-VM communication and outbound software downloads without directly bridging guests onto the physical LAN. NAT is not a complete isolation boundary; controlled security simulations will require additional isolation planning. Windows and Kali connectivity has not yet been tested because those VMs are not deployed.

## 4. Ubuntu installation and storage optimization

Ubuntu Server was installed with OpenSSH enabled. No optional featured server snaps were selected. A dedicated administrative account and consistent hostname were configured.

The guided installation used LVM. Although the virtual disk had approximately 50 GB of capacity, only 24.03 GiB was initially allocated to the root logical volume. The volume group had another 24.03 GiB available.

Read-only inspection:

```bash
lsblk
df -h
sudo vgs
sudo lvs
findmnt -no SOURCE,FSTYPE /
```

The root filesystem was confirmed to be ext4 on `/dev/mapper/ubuntu--vg-ubuntu--lv`. The logical volume and mounted filesystem were then expanded together:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
```

| Storage measurement | Before | After |
|---|---:|---:|
| Root logical volume | 24.03 GiB | 48.06 GiB |
| Root filesystem (rounded `df -h` output) | ~24 GiB | 48 GiB |
| Available root filesystem space | — | 39 GiB |
| Used root filesystem space | — | 6.5 GiB |

The VDI remains dynamically allocated; the expanded guest filesystem does not immediately consume its full capacity on the host. Host free space and future Splunk retention must still be monitored.

## 5. Connectivity and operating system verification

The installed VM was verified using the following commands:

```bash
free -h
nproc
ip -br addr
ip route
ping -c 4 1.1.1.1
ping -c 4 google.com
systemctl is-active ssh.socket
sudo ss -lntp | grep ':22 '
```

Observed results:

- 2 virtual CPUs and approximately 3.8 GiB usable guest RAM.
- Successful IPv4 internet connectivity: 4 of 4 replies from `1.1.1.1` (0% packet loss).
- Successful DNS resolution and connectivity to `google.com`: 4 of 4 replies (0% packet loss).
- OpenSSH socket active and listening on TCP port 22.
- Ubuntu packages updated; login banner reported zero immediately available updates after reboot.

Ubuntu was updated using `sudo apt update` and `sudo apt upgrade`, then rebooted. The server remains on Ubuntu 24.04 LTS; no major-release upgrade was performed.

## 6. Troubleshooting and remediation

| Issue | Diagnosis / evidence | Action and observed outcome |
|---|---|---|
| Incorrect guest subnet | Installer initially received `10.0.2.15/24`, consistent with ordinary VirtualBox NAT rather than the planned NAT Network. | Reapplied the `SOC-Lab-NAT` adapter configuration and restarted the installer. DHCP subsequently assigned an address in `10.10.10.0/24`. |
| Intermittent VM freezes | Installer froze at multiple stages; one console displayed a kernel stack trace and a `raid6` AVX2 benchmark message. Windows System Information confirmed an active hypervisor and HVCI. | Investigated virtualization compatibility and tried processor configuration troubleshooting. Installation and later SSH access succeeded. The precise cause of the freezes was not confirmed; ongoing stability monitoring is required. |
| Limited root storage | LVM had allocated only half of the volume group to the root logical volume. | Extended the LV and ext4 filesystem online. Verified 48 GiB root filesystem. |
| AppArmor failed after reboot | Journal showed parser errors involving an unexpected null byte (`0x0`) in an AppArmor tunables configuration; AppArmor initially could not retrieve profiles. | Investigated logs and package integrity; reconfigured/restarted AppArmor during remediation. Service became active and `aa-status` subsequently listed profiles. The exact corrupted file and cause were not independently established. |
| Snap services failed | `snapd.service`, `snapd.socket` and later `snapd.seeded.service` appeared as failed units. | Restarted the affected services, including the seeded service. Final `systemctl --failed` reported zero loaded units. |
| SSH connection reset from host | Local SSH login succeeded, `sshd -t` passed, but Windows SSH failed before authentication. The forwarding rule pointed to `10.10.10.0` (network address) rather than `10.10.10.10`. | Corrected the guest IP in the forwarding rule. Windows then reached OpenSSH and authenticated successfully. |

Additional kernel log observations included a `vmwgfx` unsupported-hypervisor warning and a virtual ATA read-log error. These were not established as the cause of the freezes or evidence of physical disk failure. No claim is made that the underlying virtualization issue has been permanently resolved.

Diagnostic commands used during service troubleshooting included:

```bash
systemctl --failed
sudo journalctl -b -u apparmor --no-pager
sudo dpkg -V apparmor
sudo dpkg --audit
sudo journalctl -k -b -p err --no-pager
sudo aa-status
```

The AppArmor package verification and package audit returned no output. This is encouraging but is not a comprehensive integrity check of the entire operating system. The final visible AppArmor status showed profiles listed; exact enforced-profile counts were not captured in the available evidence.

## 7. Permanent IP assignment

A VirtualBox DHCP reservation was selected instead of manually editing Netplan. This preserves automatic gateway and DNS configuration while maintaining a predictable address for future log forwarding.

On the Windows host, with the VM powered off, the existing DHCP server was inspected and a reservation was created for adapter 1 of `SOC-SIEM`:

```cmd
VBoxManage.exe list dhcpservers
VBoxManage.exe list natnetworks
VBoxManage.exe dhcpserver modify --network="SOC-Lab-NAT" --vm="SOC-SIEM" --nic=1 --fixed-address=10.10.10.10
```

After startup, `ip -br addr` confirmed `10.10.10.10/24` on `enp0s3`.

## 8. Secure remote administration

### 8.1 Localhost-only SSH port forwarding

| Rule | Value |
|---|---|
| Name | `SOC-SSH` |
| Protocol | TCP |
| Host IP | `127.0.0.1` |
| Host port | `2222` |
| Guest IP | `10.10.10.10` |
| Guest port | `22` |

Binding the host-side rule to the loopback interface avoids directly publishing SSH on the physical LAN. The server is now accessible from Windows Terminal, enabling efficient copy/paste and remote administration.

### 8.2 Ed25519 key-based authentication

A dedicated Ed25519 key pair was generated on Windows and protected with a passphrase. Only the public key was transferred to the server's `~/.ssh/authorized_keys`. The private key remains on the host, outside the project repository.

Example connection from Windows PowerShell:

```powershell
ssh -i "$HOME\.ssh\soc_lab_ed25519" -p 2222 socadmin@127.0.0.1
```

Key-based login was verified before password authentication was disabled.

### 8.3 SSH hardening

The main SSH configuration was backed up, and a separate drop-in was used for the lab security settings:

```text
# /etc/ssh/sshd_config.d/00-soc-hardening.conf
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

Configuration validation and reload procedure:

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
sudo systemctl reload ssh
```

The existing SSH session was retained while testing new sessions to avoid administrative lockout.

### 8.4 Security test results

| Test | Expected outcome | Observed outcome |
|---|---|---|
| Local SSH login before hardening | Successful | Passed |
| Remote Windows SSH login | Successful | Passed |
| Ed25519 key login | Successful | Passed |
| New key-based login after hardening | Successful | Passed |
| Password-only SSH login after hardening | Rejected | Passed (permission denied) |
| Direct root SSH login | Rejected | Configured; not separately tested |

Password-only negative test from Windows PowerShell:

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password -p 2222 socadmin@127.0.0.1
```

The rejection demonstrates a working authentication control, not a network failure. The Ubuntu account password remains available for local console login and `sudo`; disabling password authentication for SSH does not remove that password.

## 9. Evidence and repository hygiene

Suggested evidence files (add only screenshots actually captured; filenames below are suggestions):

| Filename | Evidence |
|---|---|
| `screenshots/01-virtualbox-nat-network.png` | NAT Network configuration |
| `screenshots/02-ubuntu-server-operational.png` | Successful Ubuntu login and system information |
| `screenshots/03-ssh-key-authentication.png` | Successful remote key-based login |
| `screenshots/04-ssh-hardening-config.png` | Effective SSH configuration |
| `screenshots/05-password-authentication-denied.png` | Rejected password-only SSH login |
| `screenshots/06-storage-expansion.png` | Successful LV/filesystem expansion |
| `screenshots/07-dhcp-reservation.png` | Reserved IPv4 address verification |
| `screenshots/08-system-health.png` | Zero failed systemd units |

Before publishing, crop or redact personal Windows account names, unnecessary host identifiers, and any sensitive details. Never commit passwords, passphrases, private keys, raw sensitive logs, VM disks, ISO images, or credentials. Public key fingerprints are not private keys, but can be omitted from public screenshots when unnecessary.

## 10. Status at end of session

- [x] VirtualBox NAT Network configured
- [x] Ubuntu Server installed and updated
- [x] CPU, RAM, root storage and IPv4 connectivity verified
- [x] Root logical volume and filesystem expanded
- [x] Failed AppArmor and Snap units remediated; zero failed units reported
- [x] Permanent IPv4 address configured via DHCP reservation
- [x] Localhost-only SSH forwarding configured and tested
- [x] Passphrase-protected Ed25519 key authentication tested
- [x] SSH password-only authentication rejected after hardening
- [ ] Final effective SSH settings and AppArmor enforcement counts captured as portfolio evidence
- [ ] Long-term VM stability verified
- [ ] Splunk Enterprise downloaded, integrity-checked and installed
- [ ] Splunk least-privilege execution, startup and storage limits configured
- [ ] Secure Splunk Web access and first SPL search verified
- [ ] Windows endpoint, Sysmon, Universal Forwarder and Kali simulation environment deployed
- [ ] Microsoft Sentinel integration and detection engineering completed

## 11. Next session — Splunk Enterprise

Resume at Phase 2.19. Connect to `soc-siem` using the existing SSH key, check system health and host SSD free space, then select a currently supported Splunk Enterprise Linux AMD64 package from the official download page. Verify its official checksum before installation. Configure least-privilege service execution, secure browser access (preferably through the existing SSH connection), and modest indexing/retention limits appropriate for the lab hardware. Confirm the applicable license and trial limits before depending on alerting functionality.

**Checkpoint:** Ubuntu infrastructure and remote administration are operational. Splunk has not yet been installed or configured. No log ingestion, SPL detection or SIEM functionality is claimed at this stage.

## References

- [Oracle VirtualBox 7.2 User Guide](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Splunk Enterprise official download page](https://www.splunk.com/en_us/download/splunk-enterprise.html)
