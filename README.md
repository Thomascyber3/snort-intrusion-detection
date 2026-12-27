# Intrusion Detection & Detection Engineering — Snort 3

**Author:** Thomas R. Taylor Jr.  
**Institution:** University of Maryland Global Campus (UMGC)  
**Course:** CYOP 605 — Introduction to Cyber Operations  
**Completed:** September 2026  
**Environment:** Authorized academic cybersecurity laboratory

## Project Overview

This project involved developing, implementing, and
validating custom intrusion detection rules using
Snort 3 within a controlled cybersecurity laboratory.

The objective was to identify reconnaissance-related
TCP traffic and detect ICMP communication between
virtual machines using signature-based detection
and network packet capture analysis.

## Cybersecurity Skills Demonstrated

- Intrusion detection systems (IDS)
- Detection engineering
- Signature-based detection
- Custom Snort rule development
- Security alert validation
- Network security monitoring
- TCP SYN traffic analysis
- ICMP traffic analysis
- Linux command-line operations
- Virtual laboratory configuration
- Packet capture analysis
- Security event correlation
- False-positive analysis
- Technical documentation

## Tools and Technologies

| Tool or Technology | Application |
|---|---|
| Snort 3 | Intrusion detection and alert generation |
| Kali Linux | Security monitoring and analysis |
| Windows Virtual Machine | Controlled traffic generation |
| Wireshark | Packet capture and traffic verification |
| PCAP and PCAPNG | Recorded network traffic analysis |
| TCP/IP | Network communication analysis |
| ICMP | Connectivity testing and traffic detection |
| Bash | Command-line operations |
| snort.lua | Snort configuration |
| local.rules | Custom detection rule storage |
| alert_fast | Alert output format |

## Laboratory 1: TCP Reconnaissance Detection

I examined a supplied reconnaissance packet capture
and developed a custom Snort rule to identify TCP
SYN traffic from the designated laboratory source.

### Custom Snort Rule

    alert tcp 192.168.1.100 any -> 192.168.1.0/24 any (msg:"Custom Port Scan Detected"; flags:S; sid:3000001; rev:2;)

### Rule Components

| Component | Purpose |
|---|---|
| alert | Generate an alert when traffic matches |
| tcp | Inspect TCP traffic |
| 192.168.1.100 | Designated source address |
| 192.168.1.0/24 | Laboratory destination network |
| flags:S | Match the specified SYN flag condition |
| sid:3000001 | Custom signature identifier |
| rev:2 | Rule revision number |

### Validation

I tested the custom rule against the supplied
reconnaissance packet capture.

Snort generated alerts matching the intended
TCP SYN traffic.

The rule demonstrated basic signature-based
detection and alert verification.

### Detection Limitations

The rule identifies matching SYN traffic but does
not independently distinguish a port scan from
legitimate connection establishment.

Additional thresholds, baselining, and correlation
would improve detection accuracy in production.

## Laboratory 2: ICMP Traffic Detection

I generated controlled ICMP traffic between a
Windows virtual machine and a Kali Linux virtual
machine.

### Laboratory Configuration

| System | Laboratory IP Address |
|---|---|
| Windows Virtual Machine | 10.11.27.102 |
| Kali Linux Virtual Machine | 10.11.27.100 |

### Traffic Generation

From the Windows laboratory virtual machine,
I generated ICMP traffic using:

    ping 10.11.27.100 -t

I captured the traffic in Wireshark on Kali Linux,
applied an ICMP display filter, verified the
packets, and saved the capture as icmp.pcapng.

### Custom Snort Rule

    alert icmp 10.11.27.102 any -> 10.11.27.100 any (msg:"Custom ICMP Ping Detected"; sid:3000002; rev:1;)

### Rule Validation

I processed the recorded packet capture using
Snort 3 and my local detection rules.

    snort -c /etc/snort/snort.lua -R /etc/snort/rules/local.rules -r icmp.pcapng -A alert_fast

### Documented Results

Snort successfully generated alerts for the
matching ICMP traffic from the Windows virtual
machine to the Kali Linux virtual machine.

This confirmed that the custom detection rule
matched the intended laboratory communication.

The rule matches ICMP traffic in the specified
direction and is not restricted to echo requests.

## Detection Engineering Methodology

1. Establish an authorized laboratory environment.
2. Examine or generate controlled network traffic.
3. Capture and verify network packets.
4. Identify relevant protocol characteristics.
5. Develop custom detection signatures.
6. Test detection rules against recorded traffic.
7. Verify generated alerts.
8. Document findings and detection limitations.

## Detection Results

| Detection Scenario | Signature ID | Result |
|---|---|---|
| TCP SYN reconnaissance-related traffic | 3000001 | Alerts generated |
| ICMP laboratory traffic | 3000002 | Alerts generated |

## Security Event Correlation

I evaluated the concept of sequential correlation
to strengthen intrusion detection accuracy.

For example, correlating reconnaissance alerts
with subsequent authentication attempts or
suspicious SMB activity could improve confidence
in identifying a multi-stage security incident.

This strategy was proposed during the laboratory
analysis rather than deployed in a production SOC.

## Findings and Limitations

- Both custom rules generated alerts during testing.
- Detection signatures were validated against
  recorded laboratory traffic.
- Alerts indicate matching network behavior,
  not necessarily confirmed malicious activity.
- ICMP communication can represent legitimate
  network troubleshooting.
- TCP SYN packets are part of normal TCP operation.
- Additional tuning and event correlation would
  improve detection specificity.
- The laboratory demonstrated alert generation,
  not automated traffic blocking or prevention.

## Professional Applications

This project demonstrates skills relevant to:

- Security Operations Center (SOC) Analyst
- Cybersecurity Analyst
- Detection Engineer
- Network Security Analyst
- Intrusion Detection Analyst
- Security Monitoring Analyst
- Incident Response Analyst
- Cyber Defense Analyst

## Conclusion

This laboratory demonstrated my ability to develop
custom network intrusion detection signatures,
analyze packet captures, validate generated alerts,
and document detection effectiveness and limitations.

The project provides practical evidence of my
experience with Snort 3, Kali Linux, Wireshark,
network security monitoring, and detection engineering.

## References

- [Snort 3 Rule Writing Guide](https://docs.snort.org/)
- [Snort Official Website](https://www.snort.org/)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)

## Professional Portfolio

[View my cybersecurity portfolio website](https://thomascyber3.github.io)

---

All activities were performed within an authorized
academic laboratory. The network addresses shown
are private laboratory addresses. Original packet
capture files are not distributed in this repository.


---

## Supporting Laboratory Evidence

The following original screenshots document
successful Snort 3 rule validation and network
traffic investigation within an authorized
academic cybersecurity laboratory.

### 1. TCP Reconnaissance Detection Alerts

Successfully triggered custom Snort rule
SID 3000001 against the supplied reconnaissance
packet capture.

![Snort Reconnaissance Alerts](snort-reconnaissance-alerts.png)

### 2. Reconnaissance Detection Statistics

Snort reported 66 analyzed packets and 66
generated alerts during the reconnaissance
capture investigation.

![Snort Reconnaissance Statistics](snort-reconnaissance-statistics.png)

### 3. Wireshark ICMP Packet Capture

Captured controlled ICMP traffic in Wireshark
and saved the network capture in PCAPNG format
for subsequent intrusion detection testing.

![Wireshark ICMP Capture](wireshark-icmp-capture.png)

### 4. Windows ICMP Traffic Generation

Generated controlled ICMP traffic from the
Windows virtual machine to the Kali Linux
virtual machine.

The ping test recorded 1,416 packets sent,
1,416 responses received, and zero packet loss.

![Windows Ping Results](windows-icmp-ping-results.png)

### 5. Custom ICMP Detection Alerts

Successfully triggered custom Snort rule
SID 3000002 against the recorded laboratory
ICMP traffic.

![Snort ICMP Alerts](snort-icmp-alerts.png)

### 6. Snort Packet Processing Statistics

Snort reported 20,952 total analyzed packets
while processing the recorded capture.

This number represents analyzed packets,
not the total number of ICMP alerts.

![Snort Packet Statistics](snort-icmp-packet-statistics.png)

## Custom Detection Rule Source File

[View my custom Snort 3 detection rules](local.rules)

## Verified Laboratory Results

| Measurement | Result |
|---|---:|
| Custom detection rules validated | 2 |
| Reconnaissance packets analyzed | 66 |
| Reconnaissance alerts generated | 66 |
| Successful ping responses | 1,416 |
| Ping packet loss | 0% |
| Total packets analyzed in ICMP capture | 20,952 |

---

These original laboratory screenshots and
custom detection rules demonstrate practical
experience with intrusion detection, detection
engineering, network traffic analysis, and
security alert validation.

All activities were performed in an authorized
academic laboratory. Generated alerts represent
matching traffic and do not independently
establish malicious activity.
