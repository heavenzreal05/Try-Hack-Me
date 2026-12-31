# INTRODUCTION 

Whenever an attacker wants to target a network, they first have to better understand their target. To do this, attackers perform certain actions to discover the target network. This is often one of the first steps of detecting an attacker's activity and perhaps one of the most common stages of attack a SOC analyst observes in their shift. In this room, we will explore network discovery in detail.
Room Pre-requisites

To extract the maximum benefit from this room, it is recommended that the following room be completed before proceeding.

    Network Security Essentials
    Linux Fundamentals Module

Learning Objectives

By the end of this room, we aim to understand:

    What is network discovery
    Why attackers perform network discovery
    What are the different types of network discovery
    How network discovery techniques work, and how we can detect them

Before moving forward, start the lab by clicking the Start Lab Machine button. It will take 3 minutes to load properly. The VM will be accessible on the right side of the split screen. If the VM is not visible, use the blue Show Split View button at the top of the page.

# NETWORK DISCOVERY

As discussed in the previous task, attackers start their attack by trying to discover an organisation's assets that are open to the publicly accessible internet (called the attack surface). During this discovery phase, the attacker attempts to ascertain some of the following information:

    What assets can be accessed by the attacker? 
    What are the IP addresses, ports, OS, and services running on these assets?
    What versions of services are running? Does any service have a vulnerability that can be exploited?

In short, the attacker is trying to find an opening that will allow them to exploit the network. 

Network Scanning from attacker and defender perspective
Defenders and Network Discovery

On the other hand, defenders also sometimes run software that performs network discovery activity. During this activity, defenders want to achieve the following goals:

    Inventory the organisation's assets and ensure all assets are documented.
    Ensure no unnecessary IP, port, or service is open, and whatever is running is necessary.
    Ensure vulnerabilities are patched, or at least the exploitable vulnerabilities are patched.

In short, defenders attempt to reduce the attack surface as much as possible.
The Challenge in Detecting Network Discovery

As you might have noticed, both attackers and defenders perform discovery actions. Multiple research organisations, web crawlers, search engines, etc., also perform similar discovery actions to map the resources present on the Internet. SOC teams must differentiate between good and bad discovery. To mitigate this challenge, SOC teams often use the following techniques.

    Allowlist known internal and benign external scanners, ensuring no alerts are triggered on those sources.
    Integrate Threat Intelligence with detection use cases and flag scanning activity only from known malicious or suspicious sources.
    Since the previous point has a chance of missing some malicious scanning activity, some teams use the Threat Intelligence to raise the severity of the alerts instead of only triggering alerts on them. In addition, they add some generic use cases to alert on scanning behavior, which we will learn about in the next tasks.
### Question: What do attackers scan, other than, IP addresses, ports, and OS version, in order to identify vulnerabilities in a network?
    Services
