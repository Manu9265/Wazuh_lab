# Experimentation lab for the Wazuh SIEM solution

**English** | [Français](README.fr.md)

> **License:** [GNU GPL v2.0 or later](LICENSE) — Copyright © 2026 Manu9265; <br>
> This document was written in large part thanks to the official [Wazuh documentation](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html) (Copyright © 2015 Wazuh, Inc., GPLv2+), adapted to a Proxmox/VMware lab.

## Table of contents

- [0. Introduction](#0-Introduction)
    - [0.1 Context](#01-Contexte)
    - [0.2 Lab description](#02-Description-du-lab)
- [1. Building the lab](#1-Installation-du-lab)
    - [1.1 Installing Proxmox on VMware](#11-Installation-de-Proxmox-sous-VMWare)
    - [1.2 Installing the lab VMs](#inst-vm-lab)
        - [1.2.1 Installing the "Wazuh-lab" VM](#installation-vm-wazuh-lab)
        - [1.2.2 Installing the Wazuh manager](#122-wazuh-manager-installation)
        - [1.2.3 Deploying a new Wazuh agent](#123-agent-deployment)
- [2. Simulating an SSH brute-force attack](#sim-ssh-bruteforce)
- 3. Honeynet _(coming soon)_

<br><br><br><br><br><br><br>

<a id="0-Introduction"></a>
## 0. Introduction

<a id="01-Contexte"></a>
### 0.1 Context

All IT infrastructures are vulnerable, and this is all the more true today in the era of AI-assisted cybersecurity.

A team in charge of an infrastructure's security should use appropriate tools to monitor it and to automate the actions to take in the event of unauthorized access to all or part of the information system. These are precisely the needs that SIEMs and XDRs address.

**SIEM: Security Information and Event Management**
=> It is a tool that aggregates and analyzes alerts coming from several systems in order to detect threats. Through its dashboard, Wazuh lets us see security events, the latest threats, and their severity.

**XDR: eXtended Detection and Response**
=> In addition to aggregating security analysis data from several systems, this tool unifies and correlates that data to reconstruct attack histories. It also makes it possible to automate the responses to threats.

This document explains how Wazuh works — it is both a SIEM and an XDR — through several simulations in a test environment. I rely on this documentation to set up the lab:
<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html>

Important note: scanning or attacking a machine without authorization is a criminal offense (article 323-1 of the French Penal Code). In my lab, only the virtual machines on the internal network — and therefore isolated from the internet — are attacked. The goal of this lab is not merely to succeed in intruding into machines, but to understand why such an intrusion was able to succeed, and to put in place effective means to prevent and respond to it.

<a id="02-Description-du-lab"></a>
### 0.2 Lab description

First, this document covers much of the virtual machines' installation, but does not cover that of the Ubuntu and Windows servers.

Once the lab-building part is done, many attack scenarios will be explored, starting with an SSH brute-force attack.

<a id="1-Installation-du-lab"></a>
## 1. Building the lab

<a id="11-Installation-de-Proxmox-sous-VMWare"></a>
### 1.1 Installing Proxmox on VMware

I chose to use VMware as the first virtualization layer, for several reasons:

- Hardware first: using my PC is more practical than using separate physical machines.
- Next, it lets me use a single NAT network card with a single virtual switch ("VMnet8", specific to VMware), instead of two network cards in NAT and "internal network" modes. Indeed, VirtualBox's NAT network is not reachable from the host PC, which forced the addition of a second card in "internal network" mode to administer the machine.
- Finally, for performance reasons: on Windows with VirtualBox, my Proxmox VM crashed several times because of that software's inefficiency at nested virtualization. With VMware, on the other hand, bugs surely exist but are less frequent.

Here are the settings chosen for my Proxmox VM:

<img src="assets/Pictures/100000010000015500000102BAE5E614.png" />

Nested virtualization must also be enabled. It is required for the VMs inside Proxmox — itself inside VMware — to work properly:

<img src="assets/Pictures/1000000100000122000000584B6632D7.png" />

<a id="111-configuration-reseau-proxmox"></a>
### 1.1.1 Proxmox network configuration

**Contents of `/etc/network/interfaces`:**

```bash
auto lo
iface lo inet loopback
iface ens33 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.119.10/24
    gateway 192.168.119.2
    bridge-ports ens33
    bridge-stp off
    bridge-fd 0

auto vmbr1
iface vmbr1 inet static
    address 10.10.10.1/24
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    post-up echo 1 > /proc/sys/net/ipv4/ip_forward
    post-up iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
    post-up iptables -A FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
    post-up iptables -A FORWARD -i vmbr0 -o vmbr1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
    post-down iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
    post-down iptables -D FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
    post-down iptables -D FORWARD -i vmbr0 -o vmbr1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

<img src="assets/Pictures/10000001000002B60000038CD8C731E4.png" />

1. Edit `/etc/network/interfaces` → network settings
2. Edit `/etc/hosts` → for correct domain name resolution
3. Run `ifreload -a` → to apply the network configuration

<img src="assets/Pictures/10000001000003F9000001B6035112D4.png" />

You must also edit the local name-resolution file `/etc/hosts`, updating it with the correct IP address:

<img src="assets/Pictures/10000001000002FA00000133148550A5.png" />

Later in the lab, I will disable the iptables rules in `/etc/network/interfaces` so that the VMs on the `vmbr1` network are isolated from the internet.

`post-up` and `post-down` are the directives run after an interface starts and stops.

<a id="inst-vm-lab"></a>
### 1.2 Installing the lab VMs

Under Proxmox, 4 virtual machines must be created. They are all on the **`vmbr1`** network.

| Machine          | OS version               | RAM              | CPU   |
|------------------|--------------------------|------------------|-------|
| Win-srv-cible    | Windows Server 2022      | 4 GB **minimum** | 1     |
| Wazuh-lab        | Ubuntu Desktop 26.04     | 8 GB **minimum** | **4** |
| vm-attaquant     | Kali Linux               | 4 GB             | 1     |
| ubuntu-srv-cible | Ubuntu Live Server 24.04 | 4 GB             | 1     |

I mentioned a "vm-attaquant" (attacker VM) among the VMs, although it can operate from outside **`vmbr1`**.

<a id="installation-vm-wazuh-lab"></a>
### 1.2.1 Installing the "Wazuh-lab" VM

From the management interface, in a web browser at the URL `192.168.119.10:8006`, we load the ISO of the Ubuntu VM we will use.

Importing the Ubuntu Desktop ISO into the `local` (pve) storage:

<img src="assets/Pictures/10000001000001C80000016A3F63BBC1.png" />

Minimum configuration recommended to install Wazuh:

<img src="assets/Pictures/10000001000001110000004629AD41A9.png" />
<img src="assets/Pictures/100000010000015A0000005A83EEBCBA.png" />
<img src="assets/Pictures/1000000100000188000000548E995465.png" />

At the end of the import, a message indicates that everything went well. The ISO is on the **`local`** storage, and we use it to create the VM on the **`local-lvm`** storage. This storage space will be used by all the VMs in my lab.

From this disk, we create an Ubuntu VM with 120 GB of storage, 8 GB of RAM and 4 vCPUs. This is the minimum configuration recommended by Wazuh for storing analysis data for 90 days.

<img src="assets/Pictures/1000000100000325000001FE3235FF69.png" />

The supported versions for installing Wazuh are the following:

<img src="assets/Pictures/10000001000002CF000001584F8FD2B5.png" />

For my part, I chose an Ubuntu Desktop 26.04 LTS version in order to test its actual compatibility in my lab.

<img src="assets/Pictures/100000010000077F000003A5559A321A-copy.png" />

<img src="assets/Pictures/1000000100000592000002C60546FF39.png" />

Once the installation is complete, I check the network configuration:

<img src="assets/Pictures/10000001000003450000017CC830902F.png" />

And I notice that my machine received an APIPA address.

I change this in the machine's network configuration file, `/etc/netplan`.

The name server address is local to VMware: `192.168.119.2`.

Contents of the `/etc/netplan` file:

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens18:
      dhcp4: false
      addresses: [10.10.10.10/24]
      routes:
        - to: default
          via: 10.10.10.1
      nameservers:
        addresses: [192.168.119.2, 1.1.1.1]
```

This configuration must be applied with `sudo netplan apply`.

`ip a` displays the network configuration of our Ubuntu VM:

<img src="assets/Pictures/10000001000003540000013467FB98A6.png" />

I run a ping to check and, if it works, I update my system with `sudo apt update && sudo apt upgrade`.

Once this is done, we move on to installing Wazuh.

<a id="122-wazuh-manager-installation"></a>
### 1.2.2 Installing Wazuh on the VM

The command shown on the Wazuh website for an all-in-one installation is this one:

```bash
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
```

<img src="assets/Pictures/10000001000004C00000017F4B1817AC.png" />

At the end of the installation, the login information is displayed:

<img src="assets/Pictures/100000010000025C0000004778CA269B.png" />

Log in to the interface with `admin:displayed_password`.

The browser displays a warning about the certificate, because it is self-signed by Wazuh. We must accept it anyway to work with this tool.

In older versions of Wazuh (4.x and earlier), the installation added the Wazuh repository to the sources. For those versions, we disable it to avoid accidental updates that could break a test lab. In that case we use the following command:

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list && sudo apt update
```

We check that Wazuh's three services are running with the command:

```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard --no-pager
```

The result should show the "active (running)" state for the three services.

I use `fstrim`, which discards unused blocks on all mounted file systems, before taking a snapshot of my VM that I name `wazuh_ok`. To do so, I run the following command from the pve command prompt:

```bash
qm snapshot 100 wazuh_ok --description 'wazuh installed, no agents'
```

The following commands are used to manage snapshots and can be useful at any time:

```bash
qm listsnapshot <vmid>
qm rollback <vmid> wazuh_ok       # revert to this state
qm delsnapshot <vmid> wazuh_ok    # delete the snapshot
```

The installation of the other virtual machines in the lab is not documented here. However, the procedure is the same:
1. Import the ISO file.
2. Install the system from the ISO file.
3. Configure the network settings. Refer to the first part for an example.

<a id="123-agent-deployment"></a>
### 1.2.3 Deploying a new agent on the target machines

The procedure for deploying a new agent is very well described on the Wazuh website, of which here is a screenshot:

<img src="assets/Pictures/deploy-new-agent-from-ui-options1.png" />

This command must be copied, pasted and executed in the console of the machine whose activity we want to monitor. I connected to the target machines' consoles over SSH to easily paste the command.

An agent is a service running on the device we want to monitor, which sends the Wazuh server information about modified configurations or connection attempts.

I connect to the ubuntu-srv-cible machine over SSH from the Wazuh manager. I then paste the full command to install the Wazuh agent for a deb amd64 system.

<img alt="image" src="assets/Pictures/100000000000007400000012D3CCEECC.png" />

From my ubuntu-srv-cible, I check that the agent is present with the following command:

```bash
systemctl status wazuh-agent.service
```

<img src="assets/Pictures/100000010000041A000001F79BC6C79D.png" />

I notice that the agent is disabled, so I run the following three commands in order:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

And I check once more:

```bash
sudo systemctl status wazuh-agent
```

The status should now be "enabled" and "active (running)".

<a id="124-win-srv-cible"></a>
#### 1.2.4 Installing the win-srv-cible VM

During the driver installation step, no device driver is present. Here, in images, are the steps to solve this problem and continue the Windows Server installation normally:

<img src="assets/Pictures/10000000000002B500000205EAECAECE.png" />
<img src="assets/Pictures/100000000000029E000001F8A4FA444E.png" />
<img src="assets/Pictures/100000000000029A000001FB7EEB83D2.png" />
<img src="assets/Pictures/100000000000029C000001EFC9290990.png" />

The network configuration step is not shown.

Once my win-srv-cible VM is ready, I connect to it over SSH from the wazuh-lab VM to install the Wazuh agent by pasting the corresponding command.

<img src="assets/Pictures/10000001000003EB0000012027358332.png" />

To enable the agent:

<img alt="image" src="assets/Pictures/agent_activation_on_win-srv_vm.png" />

In the Wazuh manager, both agents are displayed.

<img src="assets/Pictures/10000001000003CC000000C1510AB897.png" />

The attacker machine is a Kali Linux that does not necessarily need to be on the internal `vmbr1` network. I therefore placed it on the `vmbr0` network, and added a route to the 10.10.10.0/24 network via 192.168.119.10.

At the end of this part 1, we have a lab ready to be used for several scenarios listed on the Wazuh website.

<img src="assets/Pictures/10000001000005140000007844B2EAFA.png" />

<a id="sim-ssh-bruteforce"></a>
### 2. Simulating an SSH brute-force attack

Forgetting to disable SSH password authentication opens the door to attackers on an information system and lets them launch an SSH "brute-force" attack. In this type of attack, the threat actor tries many combinations in a short time to attempt to log in to the target machine. Today, you only need to read a server's log files to realize how many SSH access attempts there are, most of the time from malicious bots.

### 2.1 Setting up the lab

The link we will follow to test this scenario is:
<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html>

On the attacker machine, a check is needed to find out whether the RDP and SSH protocols are supported.

#### 2.1.1 Configuring the attacker machine

<img src="assets/Pictures/10000001000002A9000000A28C860E98.png" />

If RDP is missing from the list, we configure it with FreeRDP. We create a list of 10 incorrect passwords in the `poc-passwords.txt` file, which we place in the user's home directory.

<img src="assets/Pictures/10000001000002FD000001402F5C5C54.png" />

#### 2.1.2 Configuring the Ubuntu server

On the ubuntu-srv-cible server, we run the following command, which checks whether SSH password authentication is enabled:

```bash
sudo sshd -T | grep -i passwordauthentication
```

The `-T` option displays the entire current configuration of the `sshd` service. `grep`, with the `-i` option, searches case-insensitively for the line containing the `passwordauthentication` string.

If the output of this command is `passwordauthentication no`, then, for our experiment to work, we enable it with the following commands:

```bash
echo "PasswordAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/01-poc-password-auth.conf
sudo systemctl reload ssh
```

If, as in my case, you encounter a permissions error on the `/run/sshd` directory, the following commands can help:

```bash
sudo install -d -m 0755 -o root -g root /run/sshd
sudo sshd -t
sudo sshd -T | grep -i passwordauthentication
```

<img src="assets/Pictures/100000010000028A000000266CB39499.png" />

This setting was already enabled, since I had connected over SSH to my Ubuntu server when I loaded the Wazuh agent onto it.

#### 2.1.3 Configuring the Windows 2022 server

On Windows, the configuration is as follows:

```powershell
notepad "$env:ProgramData\ssh\sshd_config"
```

This command opens the `sshd` configuration file with Notepad. Then set the corresponding line to `yes`:

`PasswordAuthentication yes`

<img src="assets/Pictures/10000001000001F4000000570A1D3FBA.png" />
<img src="assets/Pictures/100000010000039D00000073B47080D4.png" />

With administrator rights, we run the following cmdlets:

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

The first command sets the `fDenyTSConnections` registry key to 0, which enables RDP ("Remote Desktop Protocol"). The second command enables, in the Windows firewall, the rules of the "Remote Desktop" group.

<img src="assets/Pictures/10000000000002230000005270531AEC.png" />

The subcategory value is "Success and Failure", which allows us to audit both successful and failed connection attempts. The Wazuh agent reads the Security event channel by default. If it is set to "Success" only, then we set the correct value with this command:

```powershell
auditpol /set /subcategory:"Logon" /failure:enable
```

`auditpol` is a command-line tool built into Windows that lets you view and manage the security audit policy. This policy determines which events Windows records in the Security log.

#### 2.1.4 Configuring the wazuh-lab machine

The Wazuh monitor runs every minute. It groups the "findings" of connection attempts from the last 5 minutes, by agent and by source IP address. Each group with eight "findings" or more raises an alert.

1. Go to **Explore** > **Alerting**, select the **Monitors** tab, and click **Create monitor**.
2. Fill in the following fields:

<img src="assets/Pictures/1000000100000261000001B148F9D9F7.png" />

3. In the **Query** section, replace the content of **Define extraction query** with the following query. You should paste it rather than type it, because the editor closes the braces automatically.

```json
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "event.action": "authentication-failure"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "{{period_end}}||-5m",
              "lte": "{{period_end}}",
              "format": "epoch_millis"
            }
          }
        }
      ]
    }
  },
  "aggregations": {
    "by_source": {
      "composite": {
        "sources": [
          {
            "agent": {
              "terms": {
                "field": "wazuh.agent.name"
              }
            }
          },
          {
            "source_ip": {
              "terms": {
                "field": "source.ip"
              }
            }
          }
        ]
      }
    }
  }
}
```

4. In the **Triggers** section, click **Add Trigger** and fill in the fields with the following values:

<img src="assets/Pictures/1000000100000280000000C5545FCDF4.png" />

5. Replace the content of **Trigger condition** with the following condition:

```json
{
  "buckets_path": {
    "failures": "_count"
  },
  "parent_bucket_path": "by_source",
  "script": {
    "source": "params.failures >= 8",
    "lang": "painless"
  }
}
```

The detection threshold is `params.failures >= 8`. It counts findings, not attempts. Each wrong SSH password generates a finding, and each SSH connection with an unknown user adds more; so the 10 attempts of the attack generate about 20 findings.

6. Click **Create**.

**Simulating the attack**

We run these commands from the attacker machine. Each one tries 10 passwords for a user that does not exist.

1. We launch the attack against ubuntu-srv-cible:

```bash
hydra -l poc-attacker -P ~/poc-passwords.txt -t 4 ssh://<UBUNTU_IP>
```

<img src="assets/Pictures/10000001000004E7000000966F72CF21.png" />

In Threat Hunting, in the Findings tab, ten new entries appeared in the table:

<img src="assets/Pictures/threat-hunting_findings_ssh.png" />

The screenshots above clearly show that the alerts targeting the Windows server are reported. At first, however, the logs did not mention any access attempt targeting the Ubuntu server.

The cause was that the SSH service was not listening on the ubuntu-srv-cible machine: a manual connection attempt from the attacker machine (`ssh faux_user@<UBUNTU_IP>`) returned "Connection refused". Since no connection succeeded, no authentication failure was recorded in the log, and so Wazuh had nothing to detect. After installing, starting and enabling the SSH service on the target (`sudo systemctl enable --now ssh`), then checking that it was indeed listening on port 22 (`sudo ss -tlnp | grep :22`), I relaunched the attack: the attempts were then correctly logged and detected by Wazuh.

## License

Copyright © 2026 Manu9265;

This documentation is free: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later version. It is distributed in the hope that it will be useful, but **WITHOUT ANY WARRANTY**, either express or implied. See the [LICENSE](LICENSE) file or <https://www.gnu.org/licenses/> for the full text.

This document is based on the Wazuh "Detecting a brute-force attack" documentation:
Original work Copyright © 2015 Wazuh, Inc. (GPLv2+), source <https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html>.
Modifications by Manu9265: adaptation to a Proxmox/VMware lab. A French version is available in [README.fr.md](README.fr.md).
