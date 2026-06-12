The most critical finding of this assessment was the identification of a severely compromised service (UnrealIRCd version 3.2.8.1). This specific version contains a notorious, commercially exploitable backdoor known as Trojan Horse, tracked as (CVE-2010-2075) that allows unauthenticated, remote attackers to execute arbitrary code with the privileges of the executing process—often resulting in full system compromise.
I successfully exploited this vulnerability, gaining root administrative access to the target host. This highlights a critical gap in patch management and asset visibility that requires immediate remediation.

METHODOLOGY
Tools used are Kali linux as the attacking machine and Metasploitable 2 as the target machine. Other tolls used are nmap, searchsploit and Metasploit.
I used nmap -sn 192.168.56.0/24 for full network scanning to discover available hosts. I use nmap -sV -T 4 --top-ports 1000 192.168.56.102 to discover open ports on the exploited host machine. I also used searchsploit unrealIRCd to know if the service is exploitable, then I used Metasploit through the exploit payload cmd/linux/http/x86/meterpreter/reverse_tcp for exploitation.

KEY FINDINGS & IMPACT
•	Vulnerability Identified: UnrealIRCd 3.2.8.1 Remote Code Execution (Backdoor)
•	Severity: Critical (CVSS v3.1 Score: 9.8)
•	Exploitation Success: High. An interactive, command-line access (reverse shell) was achieved instantly without needing valid user credentials.
•	Potential Business Impact: Full System Takeover: Attackers can steal, alter, or delete sensitive data hosted on the server. 
•	Lateral Movement: The compromised server can be used as a pivot point to launch further attacks deeper into a company’s internal network.
•	Operational Disruption: Malicious actors could deploy ransomware, disrupt IRC/communication services, or enlist the server into a botnet.

RISK ANALYSIS/BUSINESS IMPACT
Likelihood	Impact	Exposure
The likelihood for this vulnerability to pose risk to a business is HIGH because the vulnerability gives attackers direct entry into a business network which can lead to network shutdown, employees and customers get disconnected, communication stops and business goes offline.	The impact to business is HIGH because it can cause financial damage, damaged client trust, brand damage and regulatory sanctions.	The exposure is equally HIGH because the business is directly exposed to threat since the attacker does not need valid user credentials to break into the company network rather the compromised unrealIRCd 3.2.8.1 gives the attacker direct access into the network.

MITIGATION/RECOMMENDATION
Short term mitigation
•	Isolate the affected unrealIRCd server and cut external network access to prevent lateral movement. This can be done either by going through the network provider’s control panel to terminate network connection or by running the command “systemctl stop unrealircd” to halt the service.
•	Deploy intrusion detection (IDS/IPS) since configuring this will help alert the team immediately the backdoor is accessed and help block malicious packets to stop attacks before they cause damage.
•	Implement file integration monitoring tool like Wazuh to alert the team of unauthorized modifications on the IRCd configuration.
Long term mitigation
•	Upgrade to the latest patched unrealIRCd6 series which features active security patching and modern configuration syntax.
•	Re-evaluate directory permissions and apply strict access controls on the host machine. Train employees and restrict their shell access to further minimize any surface for privilege escalation.
•	Set up egress filtering using strong firewall restrictions to prevent compromised systems from establishing reverse shells back to external attacker network.
