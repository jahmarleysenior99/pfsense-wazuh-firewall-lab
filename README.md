# pfSense Firewall + Wazuh SIEM Lab

A home lab that combines **network administration** (pfSense firewall, routing, DHCP, firewall rules) with **security monitoring** (forwarding firewall logs to Wazuh and writing a custom detection rule).

**Result:** a Windows Server client behind pfSense tries to reach `8.8.8.8`, pfSense blocks and logs it, the log is forwarded over syslog to Wazuh, and a custom rule raises a **level 7 alert**.

---

## What I built

- Deployed **pfSense CE 2.9.2** in VirtualBox as a router/firewall between a home network (WAN) and an isolated lab network (LAN).
- Placed my **Windows Server 2022** domain controller (IAM-DC1, from my [Active Directory lab](https://github.com/jahmarleysenior99/iam-lab-active-directory-wazuh)) behind pfSense and confirmed its traffic routes through it.
- Created a **firewall rule** on the LAN that blocks ICMP from the lab network to `8.8.8.8`, with logging enabled.
- Configured pfSense **remote logging** (syslog, UDP 514) to send firewall events to my **Wazuh 4.14** server.
- Configured Wazuh to **receive syslog** and wrote a **custom rule (ID 100200)** that alerts on pfSense blocked traffic.

## Lab topology

| Machine | Role | Network | IP |
|---|---|---|---|
| pfSense (`pfsense-lab`) | Firewall / router / DHCP | WAN: bridged | 192.168.0.27 |
| | | LAN: internal network `labnet` | 192.168.50.1 |
| IAM-DC1 (Windows Server 2022) | Client behind the firewall | `labnet` | 192.168.50.100 |
| Wazuh server | SIEM | Bridged | 192.168.0.24 |

Host: Windows PC, 16 GB RAM, VirtualBox.

```
 IAM-DC1 (192.168.50.100)
        |  labnet (192.168.50.0/24)
   pfSense LAN 192.168.50.1
   pfSense WAN 192.168.0.27 ---> home router ---> Internet
        |
        |  syslog UDP 514 (firewall events)
        v
   Wazuh 192.168.0.24  -->  rule 100200  -->  alert
```

---

## Walkthrough and evidence

### 1. pfSense installed and configured
Ran the setup wizard (hostname, DNS 1.1.1.1 / 8.8.8.8, Europe/London time zone, new admin password). Verified WAN and LAN addresses on the console and dashboard.

![pfSense console](screenshots/pfsense-console-wan-lan.png)
![pfSense dashboard](screenshots/pfsense-dashboard.png)

### 2. Client behind the firewall
IAM-DC1 got an address on the lab network with pfSense as gateway. `tracert` shows the first hop is pfSense (192.168.50.1), then the home router, then the internet.

![DC1 ipconfig](screenshots/ipconfig.png)
![Baseline tracert](screenshots/pfsense-baseline-tracert.png)

### 3. Firewall rule
Added a rule on the LAN tab, above the default allow rule: **Block, IPv4, ICMP, source LAN subnets, destination 8.8.8.8, logging on.**

![LAN rules before](screenshots/pfsense-lan-rules-before.png)
![Block rule form](screenshots/pfsense-block-rule-form.png)
![LAN rules after](screenshots/pfsense-lan-rules-after.png)

### 4. Testing the rule
- `ping 8.8.8.8` from DC1: **100% loss** (blocked).
- `ping 8.8.4.4` from DC1: **0% loss** (control, still allowed).

The block entries then show in the pfSense firewall log.

![Blocked ping](screenshots/pfsense-block-test-ping.png)
![Control ping](screenshots/pfsense-control-ping.png)
![pfSense firewall log](screenshots/pfsense-firewall-log-block.png)

### 5. Forwarding logs to Wazuh
pfSense: Status > System Logs > Settings > Remote Logging, sending **Firewall Events** to `192.168.0.24:514`.

On Wazuh I added a syslog listener to `ossec.conf` that only accepts the pfSense IP (after making a backup):

```xml
<ossec_config>
  <remote>
    <connection>syslog</connection>
    <port>514</port>
    <protocol>udp</protocol>
    <allowed-ips>192.168.0.27</allowed-ips>
  </remote>
</ossec_config>
```

Checked that `wazuh-remoted` was listening on UDP 514 and that pfSense packets were arriving.

![pfSense remote logging](screenshots/pfsense-remote-syslog-settings.png)
![Wazuh server IP](screenshots/wazuh-server-ip.png)
![Wazuh syslog listener config](screenshots/wazuh-syslog-listener-config.png)
![Wazuh listening on 514](screenshots/wazuh-listening-514.png)
![Wazuh receiving pfSense syslog](screenshots/wazuh-receiving-pfsense-syslog.png)

### 6. Seeing the events in Wazuh
Pings were blocked and arrived, but **no alert fired**, because Wazuh has no default rule for pfSense `filterlog` lines. To confirm the logs were arriving I temporarily set `<logall>yes</logall>` so they were stored in `archives.log`:

![Wazuh archive shows blocked events](screenshots/wazuh-archive-pfsense-block-events.png)

### 7. Custom detection rule
Added to `/var/ossec/etc/rules/local_rules.xml`:

```xml
<group name="local,pfsense,">
  <rule id="100200" level="7">
    <match>filterlog</match>
    <regex>,match,block,</regex>
    <description>pfSense firewall blocked traffic (lab test)</description>
  </rule>
</group>
```

After restarting `wazuh-manager`, the next blocked pings produced alerts:

```
Rule: 100200 (level 7) -> 'pfSense firewall blocked traffic (lab test)'
```

![Wazuh alert for rule 100200](screenshots/wazuh-alert-rule-100200.png)

The same alerts in the Wazuh dashboard (Threat Hunting > Events):

![Wazuh dashboard showing pfSense blocked-traffic alerts](screenshots/wazuh-dashboard-alert.png)

Afterwards I set `<logall>` back to `no` and restarted `wazuh-manager`, so full event archiving was only on while troubleshooting.

---

## What I learned / problems I solved

- **Rule order matters.** pfSense checks rules top to bottom, so the block rule has to sit above the default "allow LAN to any" rule.
- **Duplicate rule IDs are ignored.** My first rule reused ID 100100, which already existed from my earlier SIEM project. `wazuh-logtest` warned about it, so I changed it to 100200 and it worked.
- **Receiving logs is not the same as alerting on them.** Logs arrived but nothing alerted until I wrote a rule. `tcpdump` (packets arriving) and `archives.log` (events stored) helped me find where the chain was breaking.
- **Resource limits are real.** Running three VMs exhausted host memory and crashed the PC. I lowered VM RAM (Wazuh 5 GB, DC1 3 GB, pfSense 2 GB) and started the VMs one at a time.
- **Log forwarding needs the right source filter.** The listener only accepts the pfSense IP.

## Limitations (honest scope)

- This is a **learning lab**, not a production design.
- The firewall rule is a **blocklist** (block one destination, allow the rest), **not a default-deny allowlist**.
- The test blocks **ICMP to one IP** purely to generate a predictable log event.
- Wazuh has **no decoder** for pfSense `filterlog` in this setup, so the custom rule matches on text (`match` / `regex`) rather than parsed fields.
- Only **firewall events** are forwarded, not the full pfSense system log.
- `logall` was enabled temporarily for troubleshooting and has since been set back to `no`.

## Possible next steps

- Write a decoder for `filterlog` so fields (source IP, destination IP, port, protocol) are parsed.
- Build a default-deny LAN policy with explicit allow rules.
- Add alerts for repeated blocks from one source (possible scanning).

## Tools

pfSense CE 2.9.2 · Wazuh 4.14 · VirtualBox · Windows Server 2022 · syslog (UDP 514) · PowerShell / SSH · tcpdump
