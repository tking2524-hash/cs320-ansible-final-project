# CS320 Ansible Final Project

**Author:** Tina King  
**Institution:** Bay Mills Community College  
**Course:** CS320  
**Semester:** Fall 2026  
**Project status:** All nine automation playbooks successfully executed and tested for idempotence.

## Table of Contents

- [Project overview](#project-overview)
- [Lab environment](#lab-environment)
- [Repository structure](#repository-structure)
- [Prerequisites and installation](#prerequisites-and-installation)
- [Inventory and credentials](#inventory-and-credentials)
- [Running the playbooks](#running-the-playbooks)
- [Implementation and verification](#implementation-and-verification)
- [Testing results](#testing-results)
- [Security considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Applications in tribal communities](#applications-in-tribal-communities)
- [Evidence and version control](#evidence-and-version-control)
- [Known limitations](#known-limitations)
- [References](#references)
- [License](#license)

## Project overview

This project demonstrates how Ansible can automate system administration, software deployment, security configuration, monitoring, patch management, and network services across Windows and Linux systems. The project uses reusable roles, YAML playbooks, inventory groups, Jinja2 templates, handlers, encrypted credentials, and Git version control.

The goal is to reduce repetitive administrative work, maintain consistent configurations, improve security, and verify that automated changes produce the intended results. Each of the nine required playbooks was successfully executed and rerun to verify idempotence. The final repeat executions reported zero changes, zero unreachable hosts, and zero failed tasks.

## Lab environment

| Component | Configuration |
|---|---|
| Virtualization | Proxmox VE |
| Primary controller | Ubuntu on Windows Subsystem for Linux (WSL) |
| Secondary controller | AlmaLinux, Python virtual environment `~/ansible-venv` |
| Windows target | Windows 11 Education, build 26300 |
| Windows hostname | `DESKTOP-M520BMK` (Proxmox VM `TK-CS320-W11`) |
| Windows LAN IP | `10.2.37.240` |
| WSL gateway / Windows address from WSL | `172.24.224.1` |
| Linux target | AlmaLinux 10.3 at final web verification (initially 10.2) |
| Linux hostname | `TK-CS320-AL10` |
| Linux IP | `10.2.37.97` |
| Linux management account | `tking` |
| Linux connection | SSH, TCP 22, ED25519 public-key authentication |
| Windows connection | WinRM HTTPS, TCP 5986, NTLM |
| Linux privilege escalation | sudo |
| Managed Linux Python | `/usr/bin/python3.12` at initial connectivity verification |

The Windows VM hosts the primary WSL controller. Rebooting Windows would therefore interrupt playbooks running inside WSL. To solve this problem, Ansible and its Windows dependencies were installed in a virtual environment on AlmaLinux. Windows playbooks that may reboot the target are executed directly from the AlmaLinux Proxmox console.

```mermaid
flowchart TD
    subgraph W[Windows 11 VM - 10.2.37.240]
        P[WSL Ubuntu primary Ansible controller]
        T[Windows managed target]
        P -->|WinRM HTTPS 5986 via WSL gateway| T
    end
    L[AlmaLinux 10 - 10.2.37.97<br/>Linux target and secondary controller]
    P -->|SSH TCP 22| L
    L -->|WinRM HTTPS TCP 5986| T
```

The addresses above describe the classroom lab. Adjust them for another environment. WSL gateway addresses may change following a restart.

## Repository structure

The main project files are organized as follows. Standard Ansible role scaffolding is omitted from this simplified tree.

```text
ansible-final-project/
├── ansible.cfg
├── requirements.yml
├── README.md
├── LICENSE
├── .gitignore
├── evidence/
├── inventories/
│   ├── hosts.yml
│   └── group_vars/
│       ├── linux/
│       └── windows/
├── playbooks/
│   ├── install_software_windows.yml
│   ├── configure_security_windows.yml
│   ├── enable_bitlocker.yml
│   ├── system_monitoring_windows.yml
│   ├── windows_updates_reboot.yml
│   ├── configure_nginx.yml
│   ├── configure_firewall_linux.yml
│   ├── install_email_server.yml
│   └── configure_freeradius.yml
└── roles/
    ├── windows_software/
    ├── windows_security/
    ├── windows_bitlocker/
    ├── windows_monitoring/
    ├── windows_updates/
    ├── nginx/
    ├── linux_firewall/
    ├── email_server/
    └── freeradius/
```

Roles separate tasks, defaults, templates, handlers, and other supporting files as applicable. The actual encrypted `vault.yml` files are intentionally excluded from version control and must be created locally.

## Prerequisites and installation

Before using the project, prepare an authorized lab environment with a Linux controller, Windows 11 Education or another suitable edition, and an AlmaLinux 10 target. Ensure that the Windows target has a ready TPM, a usable backup, administrator credentials, and network access to its update and software sources. The BitLocker role assumes an already fully encrypted operating system volume.

On a Linux controller with Python, pip and virtual environment support installed:

```bash
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
python -m pip install --upgrade pip
python -m pip install ansible pywinrm
cd ~/ansible-final-project
ansible-galaxy collection install -r requirements.yml
```

For a fresh copy, clone the repository using its GitHub clone URL before changing to the project directory. No public repository URL is assumed here.

The project uses these Ansible collections:

```yaml
---
collections:
  - name: ansible.windows
  - name: community.windows
  - name: chocolatey.chocolatey
  - name: ansible.posix
  - name: community.general
  - name: community.crypto
```

`ansible.cfg` identifies the inventory and role paths, enables SSH host key checking, and disables retry files:

```ini
[defaults]
inventory = inventories/hosts.yml
roles_path = roles
host_key_checking = True
retry_files_enabled = False
```

Install the dependencies on the secondary controller as well. Transfer updated roles and playbooks securely to that controller when Windows tasks require a reboot. Do not copy unrelated secrets or private SSH keys.

### Prepare Linux connectivity

- Ensure SSH, Python 3, and Firewalld are installed and operational.
- Install the controller's public SSH key for the approved management account and verify the target's SSH host key.
- Confirm the SSH `AllowUsers` policy includes the intended management account.
- Retain SELinux enforcing mode and the source-restricted SSH firewall rule.
- Ensure the management account can use sudo.
- Adjust the interpreter path in the inventory if necessary.

### Prepare Windows connectivity

- Use an authorized local or domain administrator account and its password, not a Windows Hello PIN.
- Enable and start WinRM and configure an HTTPS listener with an appropriate server certificate on TCP 5986.
- Permit access only from the intended controllers. The lab firewall rule allows `10.2.37.97` and `172.24.224.0/20`.
- Keep unencrypted WinRM disabled; Basic authentication is not needed for this NTLM configuration.
- Use a trusted certificate and a matching hostname in production. The lab uses a self-signed certificate and bypasses certificate verification.
- Verify the HTTPS listener with `winrm enumerate winrm/config/listener` in elevated PowerShell.

### Microsoft 365 prerequisite

Download the [Microsoft Office Deployment Tool](https://www.microsoft.com/en-us/download/details.aspx?id=49117) from Microsoft and extract it to `C:\ODT` on the Windows target. Verify that `C:\ODT\setup.exe` exists. The role uses an XML template to install the 64-bit `O365ProPlusRetail` product on the Current Channel. A suitable Microsoft 365 license is required for activation; activation was not independently verified in this lab.

## Inventory and credentials

### Inventory

The following illustrates the lab inventory used by the primary controller. Update the IP addresses and account names for a different environment.

```yaml
---
all:
  children:
    linux:
      hosts:
        alma01:
          ansible_host: 10.2.37.97
      vars:
        ansible_user: tking
        ansible_connection: ssh
        ansible_port: 22
        ansible_python_interpreter: /usr/bin/python3.12
        ansible_become: true
    windows:
      hosts:
        win01:
          ansible_host: 172.24.224.1
      vars:
        ansible_connection: winrm
        ansible_port: 5986
        ansible_winrm_scheme: https
        ansible_winrm_transport: ntlm
        ansible_winrm_server_cert_validation: ignore
        ansible_user: "{{ vault_windows_user }}"
        ansible_password: "{{ vault_windows_password }}"
```

The secondary controller uses the Windows LAN address through the command-line override `-e ansible_host=10.2.37.240` when targeting Windows-only playbooks. Do not apply this override to a play that also targets Linux.

### Ansible Vault

Create local encrypted variable files using the same Vault password for this lab, or configure separate Vault identities if desired.

```bash
mkdir -p inventories/group_vars/{windows,linux}
ansible-vault create inventories/group_vars/windows/vault.yml
```

Enter the following structure, replacing the placeholders privately:

```yaml
---
vault_windows_user: 'YOUR_WINDOWS_ADMIN_USERNAME'
vault_windows_password: 'YOUR_WINDOWS_ADMIN_PASSWORD'
```

Create the Linux Vault file:

```bash
ansible-vault create inventories/group_vars/linux/vault.yml
```

```yaml
---
vault_radius_user_password: 'YOUR_RADIUS_USER_PASSWORD'
vault_radius_shared_secret: 'YOUR_RADIUS_SHARED_SECRET'
```

Use different strong lab-only RADIUS credentials compatible with the configuration template. Do not reuse production or personal account passwords. Do not place actual secrets in this README, role defaults, screenshots, or Git commits.

Use `ansible-vault edit` to modify an existing encrypted file rather than recreating it. Confirm that the files begin with the Ansible Vault header and that they are ignored by Git:

```bash
git check-ignore inventories/group_vars/windows/vault.yml inventories/group_vars/linux/vault.yml
git ls-files | grep 'vault.yml'
git log --all --oneline -- inventories/group_vars/windows/vault.yml inventories/group_vars/linux/vault.yml
```

The first command should display both paths. The remaining commands should return no matches. These checks were successful at the end of the project; they are not a comprehensive secret scan of all repository content.

### Connectivity verification

From WSL:

```bash
ansible linux -m ansible.builtin.ping -K --ask-vault-pass
ansible windows -m ansible.windows.win_ping --ask-vault-pass
```

From the AlmaLinux secondary controller:

```bash
source ~/ansible-venv/bin/activate
cd ~/ansible-final-project
ansible windows -m ansible.windows.win_ping -e ansible_host=10.2.37.240 --ask-vault-pass
```

Both managed targets returned `pong`. Linux sudo escalation was also verified with `whoami` returning `root`.

## Running the playbooks

Run commands from the project root. Check syntax and task lists before applying changes:

```bash
ansible-playbook playbooks/configure_freeradius.yml --syntax-check --ask-vault-pass
ansible-playbook playbooks/configure_freeradius.yml --list-tasks --ask-vault-pass
```

Use the AlmaLinux Proxmox console for the Windows playbooks below. Ensure the Windows VM backup and recovery password are available outside the VM before any operation that may restart Windows. Copy the current Windows roles, inventory and encrypted Windows Vault to the secondary controller securely as needed.

### 1. Windows software installation

```bash
ansible-playbook playbooks/install_software_windows.yml -e ansible_host=10.2.37.240 --ask-vault-pass
```

### 2. Windows security configuration

```bash
ansible-playbook playbooks/configure_security_windows.yml -e ansible_host=10.2.37.240 --ask-vault-pass
```

### 3. BitLocker protection

The role is intentionally staged. Create a usable VM backup (including TPM state where applicable) before making changes. The first run prepares the recovery protector and stops before explicit TPM configuration and protection activation.

```bash
ansible-playbook playbooks/enable_bitlocker.yml -e ansible_host=10.2.37.240 --ask-vault-pass
```

Securely back up and verify access to the recovery password outside the Windows VM. Do not reboot until the recovery information is available. Adding protectors may affect the protection state. Only after verifying the backup, run:

```bash
ansible-playbook playbooks/enable_bitlocker.yml -e ansible_host=10.2.37.240 -e bitlocker_recovery_backup_confirmed=true --ask-vault-pass
```

Never set the confirmation variable merely to bypass the safety check. The role does not automate recovery-key escrow or encrypt a previously unencrypted drive.

### 4. Windows system monitoring

```bash
ansible-playbook playbooks/system_monitoring_windows.yml -e ansible_host=10.2.37.240 --ask-vault-pass
```

### 5. Windows updates and reboots

```bash
ansible-playbook playbooks/windows_updates_reboot.yml -e ansible_host=10.2.37.240 --ask-vault-pass
```

### 6–9. Linux automation

Run the Linux playbooks from WSL. The Vault argument is included for all Linux plays because the Linux group now contains an encrypted variables file.

```bash
ansible-playbook playbooks/configure_nginx.yml -K --ask-vault-pass
ansible-playbook playbooks/configure_firewall_linux.yml -K --ask-vault-pass
ansible-playbook playbooks/install_email_server.yml -K --ask-vault-pass
ansible-playbook playbooks/configure_freeradius.yml -K --ask-vault-pass
```

## Implementation and verification

### Windows software installation

The `windows_software` role installs Chocolatey, Google Chrome, Mozilla Firefox and VLC Media Player. Microsoft 365 is installed using the Office Deployment Tool and a Jinja2 XML template. Registry checks prevent unnecessary Office reinstalls. The role checks for pending reboots, handles them when necessary, and verifies installed applications.

| Verified software | Observed version |
|---|---|
| Chocolatey | 2.7.5 |
| Google Chrome | 158.0.8127.89 |
| Mozilla Firefox | 161.0 |
| VLC Media Player | 3.0.24 |
| Microsoft 365 Apps for enterprise (x64) | 16.0.20625.20142 |

These are observed lab versions, not pinned installation requirements.

### Windows security configuration

The `windows_security` role enables all three Windows Firewall profiles, preserves a source-restricted WinRM HTTPS rule and ensures Defender real-time protection is enabled. The verification tasks check the effective configuration. Defender antivirus, real-time protection, and antimalware service status all returned `True`.

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-NetFirewallRule -DisplayName "Ansible WinRM HTTPS" |
    Select-Object DisplayName, Enabled, Direction, Action
Get-MpComputerStatus |
    Select-Object AntivirusEnabled, RealTimeProtectionEnabled, AMServiceEnabled
```

### BitLocker protection

The `windows_bitlocker` role verifies TPM readiness, creates a recovery protector when needed, requires confirmation of an external recovery backup, configures the TPM protector and resumes protection. Sensitive task output is suppressed with `no_log: true`.

Final verification showed C: fully encrypted at 100%, protection `On`, and both `RecoveryPassword` and `Tpm` protector types present.

```powershell
Get-BitLockerVolume -MountPoint 'C:' |
    Select-Object MountPoint, VolumeStatus, ProtectionStatus, EncryptionPercentage
(Get-BitLockerVolume -MountPoint 'C:').KeyProtector |
    Select-Object KeyProtectorType
```

### Windows system monitoring

The `windows_monitoring` role gathers CPU, memory and disk information using PowerShell CIM queries. It generates warnings when configurable utilization thresholds are exceeded and does not modify system configuration.

| Resource | Observed utilization | Warning threshold |
|---|---:|---:|
| CPU (8 cores, 8 logical processors) | 14% | 80% |
| Memory (7.93 GB total, 4.77 GB used) | 60.16% | 80% |
| C: drive (198.99 GB total, 65.92 GB used) | 33.13% | 85% |

All three measurements were below their thresholds during the captured test. Utilization varies over time. Capacity values are reported in binary-based GB by the PowerShell calculations.

### Windows updates and reboots

The `windows_updates` role searches for and installs selected critical, security, rollup, quality and definition update categories. It supports automatic rebooting, waits for connectivity, compares boot times, verifies BitLocker and checks for remaining updates. The final assertions passed and the repeated run made no changes. The exact number of updates installed and whether this particular update run triggered a reboot were not established by the retained screenshots. Automatic reboot handling was demonstrated earlier during software installation.

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending |
    Select-Object -First 10 HotFixID, Description, InstalledOn
Get-CimInstance Win32_OperatingSystem | Select-Object LastBootUpTime
```

### NGINX web server

The `nginx` role installs NGINX, generates a private key and self-signed TLS certificate using `community.crypto`, deploys a personalized HTML page and server configuration through Jinja2 templates, and reloads the service with a handler when needed.

NGINX version 1.26.3 was observed. Both HTTP and HTTPS returned `200 OK`, and the personalized webpage was displayed successfully from the Windows browser. The webpage includes server information, the course, institution and a discussion of automation in tribal communities.

- HTTP: `http://10.2.37.97`
- HTTPS: `https://10.2.37.97`

```bash
sudo nginx -t
systemctl is-enabled nginx
sudo ss -tlnp | grep nginx
curl -I http://10.2.37.97
curl -k -I https://10.2.37.97
```

The `-k` test is a lab-only certificate verification bypass. It confirms HTTPS reachability but not server identity.

### Linux firewall

The `linux_firewall` role manages Firewalld in the public zone and enables HTTP and HTTPS both immediately and permanently. It preserves existing services and the restricted SSH rich rule. The active interface was `ens18`; persistent interface assignment may be managed by NetworkManager.

| Service | Protocol/port | Access |
|---|---|---|
| SSH | TCP 22 | Restricted to 10.2.37.240/32 by existing rich rule |
| HTTP | TCP 80 | Allowed in public zone |
| HTTPS | TCP 443 | Allowed in public zone |
| Cockpit | TCP 9090 (standard service) | Existing service retained |
| DHCPv6 client | UDP 546 (standard service) | Existing service retained |

```bash
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --list-all
```

### Postfix email server

The `email_server` role installs Postfix, creates the locked, non-interactive `finalmail` account, configures local mail delivery, restores SELinux contexts, validates configuration and enables the service. External delivery and relaying are disabled in the lab configuration. The test message is sent only if its body is not already present in the local mailbox.

Postfix 3.8.5 was observed. The service was enabled and listening only on `127.0.0.1:25` and `[::1]:25`. SELinux remained enforcing. The following test message was verified in `/var/spool/mail/finalmail` on December 2, 2026:

```text
From: root@localhost
To: finalmail@localhost
Subject: CS320 Ansible Final Project

Postfix local email delivery successful.
```

```bash
sudo systemctl status postfix --no-pager
id finalmail
sudo ss -tlnp | grep ':25 '
getenforce
sudo cat /var/spool/mail/finalmail
```

### FreeRADIUS server

The `freeradius` role installs FreeRADIUS and its authentication utilities, configures a localhost client and `finalradius` test user using Vault variables, generates required lab TLS certificates, restores SELinux contexts, validates the configuration and enables `radiusd`.

The role runs `radtest` with protected output and fails unless the result contains `Access-Accept` and the command succeeds. Both final executions passed this validation. The test is local PAP authentication, not an end-to-end EAP-TLS or enterprise wireless deployment.

| Setting | Lab configuration |
|---|---|
| Client | 127.0.0.1 |
| Authentication port | UDP 1812 |
| Accounting port | UDP 1813 (standard service port) |
| Test user | finalradius |
| Authentication response | Access-Accept (playbook validation passed) |
| Credentials | Ansible Vault; restricted deployed files |

```bash
sudo systemctl is-active radiusd
systemctl is-enabled radiusd
sudo ss -ulnp | grep radiusd
getenforce
sudo firewall-cmd --list-all
```

Do not publish raw `radtest` or verbose `radiusd -XC` output because it can contain authentication secrets. The role displays a safe authentication result after successful validation. No RADIUS firewall ports were intentionally opened for external access.

## Testing results

The following results come from the successful repeat executions captured during the project. `ok` includes tasks that report changes, if any; all final repeat runs reported zero changes.

| Playbook | OK | Changed | Unreachable | Failed | Skipped |
|---|---:|---:|---:|---:|---:|
| install_software_windows.yml | 9 | 0 | 0 | 0 | 5 |
| configure_security_windows.yml | 9 | 0 | 0 | 0 | 0 |
| enable_bitlocker.yml | 8 | 0 | 0 | 0 | 1 |
| system_monitoring_windows.yml | 6 | 0 | 0 | 0 | 3 |
| windows_updates_reboot.yml | 14 | 0 | 0 | 0 | 0 |
| configure_nginx.yml | 13 | 0 | 0 | 0 | 0 |
| configure_firewall_linux.yml | 11 | 0 | 0 | 0 | 0 |
| install_email_server.yml | 12 | 0 | 0 | 0 | 1 |
| configure_freeradius.yml | 14 | 0 | 0 | 0 | 0 |

**Result: 9 of 9 playbooks successfully executed and 9 of 9 repeat-run tests passed.**

Idempotence means rerunning a configuration against a system already in the desired state does not make unnecessary changes. Monitoring results can vary and newly available updates can legitimately cause a later run to report changes. Skipped tasks are expected when their conditions are not met.

## Security considerations

- SSH uses public-key authentication and host-key checking; the existing management-source firewall restriction was retained.
- WinRM uses HTTPS and a restricted firewall rule. The pre-existing HTTP listener was retained; production deployments should review and remove unnecessary listeners.
- Windows Defender and all firewall profiles are enabled.
- BitLocker protects the Windows operating system volume. Recovery information is kept outside the VM and must never be included in submission evidence.
- Linux SELinux remains enforcing. Incorrect file contexts are restored rather than disabling SELinux.
- Ansible Vault protects Windows and RADIUS credentials at rest in the project. `no_log` and disabled diffs protect sensitive task output where configured.
- Vault files, private keys, recovery information and local secret files must remain excluded from Git and submission archives.
- RADIUS configuration files containing credentials are restricted to root and the service group. Vault encryption does not encrypt the deployed plaintext configuration or prevent privileged process inspection.
- SMTP is restricted to loopback and external delivery is disabled. RADIUS authentication is tested locally without adding network firewall exposure.
- Self-signed certificates are appropriate only for this isolated lab unless trust is explicitly configured. Production deployments should use trusted certificates and enforce identity verification.

## Troubleshooting

| Issue | Diagnosis and resolution |
|---|---|
| SSH authentication denied | SSH logs showed the `tking` account was not in `AllowUsers`. Updated the existing security configuration to permit the intended account without enabling password authentication. |
| WinRM timeout from WSL | The Windows LAN address timed out from its own WSL environment. The WSL gateway address succeeded; AlmaLinux independently reached the Windows LAN address. |
| Windows reboot dependency | WSL resides on the Windows target. Installed a secondary controller on AlmaLinux and ran reboot-capable plays through its Proxmox console. |
| BitLocker TPM protector failure | Local PowerShell revealed `0x80310030` (bootable CD/DVD media). Removing mounted installation media and restarting Windows resolved the failure. TPM and recovery protectors were subsequently verified. |
| Empty monitoring play recap | The secondary controller still had an empty role task template. Copied the completed task and defaults files individually and verified task loading. |
| Postfix startup failure | SELinux audit logs showed a denied write to `/var/lib/postfix`, which was labeled `var_lib_t`. Restored its `postfix_data_t` label and incorporated context restoration into the role. |
| FreeRADIUS YAML parsing error | Reviewed YAML and encrypted Linux variables; subsequent playbook execution successfully passed parsing. The precise original formatting error was not retained. |
| FreeRADIUS TLS validation failure | The required `server.pem` file was absent. Generated lab certificates with the package bootstrap script from `/etc/raddb/certs`, restored SELinux contexts and added an idempotent bootstrap task to the role. |

These issues demonstrated the importance of inspecting logs, validating configurations, isolating failures and converting successful troubleshooting steps into repeatable automation.

## Applications in tribal communities

Automation can provide practical benefits to tribal governments, colleges, healthcare facilities and community organizations. Small IT teams often manage many systems while balancing limited time, staffing and resources. Reusable playbooks can reduce manual configuration work, improve consistency and free staff to focus on supporting users and delivering reliable services.

In healthcare, repeatable patch management, endpoint protection and monitoring can support the protection of sensitive information and service availability. In tribal education and government, automated web services, authentication and server configuration can help standardize infrastructure across departments and locations. These tools must be implemented with appropriate authorization, data governance, tribal sovereignty and privacy requirements in mind. Automation supports security and compliance but does not independently establish regulatory compliance.

## Evidence and version control

The following are recommended filenames for organizing captured verification screenshots. They are an evidence index, not a claim that the files have already been copied into the repository. Keep screenshots containing sensitive or institution-specific information private and review them before sharing.

| Suggested evidence | Description |
|---|---|
| `07_ansible_windows_linux_connectivity.png` | Both targets return pong |
| `08_secondary_controller_connectivity.png` | Independent Windows connectivity from AlmaLinux |
| `11_windows_all_software_verified.png` | Four installed Windows applications |
| `13_windows_software_idempotence.png` | Software repeat-run recap |
| `15_windows_defender_verification.png` | Defender status |
| `17_windows_security_idempotence.png` | Security repeat-run recap |
| `21_bitlocker_final_verification.png` | Protection on, 100% encrypted, protector types only |
| `22_bitlocker_idempotence.png` | BitLocker repeat-run recap |
| `23_windows_system_monitoring.png` | CPU, memory and disk results |
| `24_windows_monitoring_idempotence.png` | Monitoring repeat-run recap |
| `30_windows_updates_verification.png` | Update history, boot time and BitLocker status |
| `31_windows_updates_idempotence.png` | Updates repeat-run recap |
| `35_nginx_idempotence.png` | NGINX repeat-run recap |
| `37_nginx_http_webpage.png` | HTTP browser access |
| `38_nginx_https_webpage.png` | HTTPS browser access |
| `39_linux_firewall_persistence.png` | Active and permanent firewall rules |
| `40_linux_firewall_idempotence.png` | Firewall repeat-run recap |
| `44_postfix_smtp_security.png` | Loopback SMTP and enforcing SELinux |
| `45_postfix_email_delivery.png` | Delivered test email |
| `46_postfix_idempotence.png` | Postfix repeat-run recap |
| `50_freeradius_authentication.png` | Safe authentication result, if captured |
| `52_freeradius_idempotence.png` | FreeRADIUS repeat-run recap |
| `53_final_git_commit_history.png` | Git commit history |
| `54_git_security_verification.png` | Vault exclusions and clean working tree |

Git was used throughout development. Before final documentation, the repository had 11 commits on the `main` branch, including commits for every automation role, and a clean working tree. Both actual Vault files were ignored, untracked and absent from the checked history paths.

Before publishing, inspect tracked files and history for all credentials, keys, sensitive evidence and institutional information. Do not assume `.gitignore` alone protects previously committed files. For a source-only submission archive, commit the reviewed documentation and use `git archive --format=zip --output=../ansible-final-project.zip HEAD`; this excludes untracked files but includes everything committed at HEAD. Add only separately reviewed submission evidence if required.

## Known limitations

- This is an educational lab using existing VMs, not a production-ready deployment or a clean-install acceptance test on every supported platform.
- The WSL controller depends on the Windows target; the secondary controller is needed for Windows reboot operations.
- The Windows WinRM and NGINX certificates are self-signed. The HTTPS browser warning is expected; certificate verification is bypassed for specific lab tests only.
- The NGINX logs showed a duplicate server-name warning associated with existing configuration. Its exact source was not independently confirmed or corrected; HTTP and HTTPS tests nevertheless passed.
- The BitLocker role assumes an already fully encrypted volume and requires manual recovery backup confirmation.
- Microsoft 365 requires the manually extracted Office Deployment Tool and valid licensing. Activation was not independently verified.
- The Windows update role verifies selected categories, not all possible Windows updates. The exact update installation count and update-triggered reboot were not retained in the supplied evidence.
- Postfix is local-only; no external email delivery, DNS mail routing or production mail security is demonstrated.
- FreeRADIUS uses local test authentication and lab certificates. Production EAP, certificate lifecycle management, remote network clients and accounting were not validated.
- Package and collection versions are not pinned in the documented requirements, so future installations may differ from the captured lab results.

## References

Official documentation for the tools used in the project:

- [Ansible documentation](https://docs.ansible.com/)
- [Microsoft Learn](https://learn.microsoft.com/)
- [Microsoft Office Deployment Tool](https://www.microsoft.com/en-us/download/details.aspx?id=49117)
- [Chocolatey documentation](https://docs.chocolatey.org/)
- [AlmaLinux documentation](https://wiki.almalinux.org/)
- [NGINX documentation](https://nginx.org/en/docs/)
- [Firewalld documentation](https://firewalld.org/documentation/)
- [Postfix documentation](https://www.postfix.org/documentation.html)
- [FreeRADIUS documentation](https://www.freeradius.org/documentation/)
- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [Git documentation](https://git-scm.com/docs)

## License

The intended license for the original project code is the MIT License. See `LICENSE` once the full license text and copyright notice have been added. Third-party software and dependencies remain subject to their respective licenses.

---

CS320 Ansible Final Project | Bay Mills Community College | Fall 2026
