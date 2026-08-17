# OSINT-Based Threat Intelligence Assessment: AliExpress

A defensive **Cyber Threat Intelligence (CTI)** assessment of AliExpress focused on evaluating its publicly visible digital footprint and identifying potential cybersecurity risks. The assessment used passive **Open-Source Intelligence (OSINT)** techniques to examine phishing, brand impersonation, exposed infrastructure, domain activity, email security, and malicious indicators. 

## Table of Contents

* Project Overview
* Network Topology
* Tools and Technologies
* Configuration Steps
* Results and Findings
* Author

## Project Overview

This project evaluates the external cybersecurity exposure of **AliExpress**, a global e-commerce marketplace operated by Alibaba Group.

The assessment was designed to:

* Identify potential **phishing activity** targeting the AliExpress brand.
* Detect **brand impersonation**, fraudulent websites, and look-alike domains.
* Identify publicly exposed **domains, subdomains, IP addresses, and services**.
* Assess publicly visible **email and DNS infrastructure**.
* Investigate potentially malicious or abusive **IP addresses and URLs**.
* Establish an overall external **cybersecurity risk rating**.
* Provide practical recommendations for maintaining and improving the organization's security posture.

The investigation followed a structured **CTI lifecycle** consisting of **Planning & Direction, Collection, Processing, Analysis, and Dissemination**. 

The assessment was strictly passive and ethical. No exploitation, vulnerability scanning, brute-force activity, unauthorized access, or service disruption was performed. 

## Network Topology

This project did not involve the construction or configuration of a traditional network topology. Instead, it assessed AliExpress's **public-facing digital attack surface** through passive OSINT collection.

The digital footprint examined included:

* **Primary domain:** `aliexpress.com`
* Publicly discoverable **subdomains**
* Publicly associated **IP addresses**
* Internet-facing services and hosting information
* Publicly accessible **URLs**
* **DNS and MX records**
* Organization-related email infrastructure
* Public social-media presence
* Potential look-alike domains
* Publicly indexed documents and web pages

The investigation used platforms such as **Shodan, VirusTotal, AbuseIPDB, MXToolbox, theHarvester, Sublist3r, and Google Dorks** to examine different aspects of the external attack surface. 

No significant suspicious or unnecessarily exposed infrastructure was identified within the defined assessment scope. 

## Tools and Technologies

* **Google Dorks** - Used to identify publicly indexed pages, documents, URLs, and potentially exposed information.
* **theHarvester** - Used to collect publicly available domains, subdomains, and email-related information.
* **Sublist3r** - Used to identify publicly discoverable subdomains associated with the target domain.
* **Shodan** - Used to examine publicly indexed internet-facing hosts, services, and infrastructure without exploitation.
* **VirusTotal** - Used to investigate domains, IP addresses, URLs, and security reputation indicators.
* **AbuseIPDB** - Used to review publicly reported malicious or abusive IP addresses.
* **MXToolbox** - Used to examine DNS, MX records, and publicly visible email infrastructure.
* **Wayback Machine** - Used for historical analysis of web pages and changes in the organization's public-facing presence.
* **Have I Been Pwned** - Used to check whether relevant company-related email addresses appeared in known public data breaches.
* **WHOIS** - Used for domain analysis and investigation of potential look-alike domains.
* **OSINT and CTI platforms** - Used collectively to validate and correlate findings across multiple sources. 

## Configuration Steps

1. Define the **intelligence requirements** and establish the objective of assessing AliExpress's publicly visible cybersecurity exposure.

2. Define the assessment scope to include phishing, brand impersonation, exposed infrastructure, domains, subdomains, email infrastructure, URLs, IP addresses, and related threat indicators.

3. Establish an ethical and passive OSINT methodology that excluded exploitation, active vulnerability scanning, brute-force attacks, and unauthorized access.

4. Use **Google Dorks** to search for publicly indexed AliExpress-related pages, documents, URLs, and potentially exposed information.

5. Use `theHarvester` to identify publicly available domains, subdomains, and email-related information.

6. Use `Sublist3r` to discover publicly known subdomains associated with the AliExpress domain.

7. Use **Shodan** to review publicly indexed internet-facing hosts, services, and infrastructure.

8. Use **Wayback Machine** to compare historical and current public-facing web pages and identify relevant infrastructure or content changes.

9. Use **WHOIS** information to investigate domains and identify potential look-alike or brand-impersonation domains.

10. Use **VirusTotal** to examine URLs, domains, IP addresses, and available security reputation information.

11. Use **AbuseIPDB** to review IP addresses for publicly reported malicious or abusive activity.

12. Use **MXToolbox** to examine DNS records, MX records, and publicly visible email infrastructure.

13. Use **Have I Been Pwned** to check relevant company-related email addresses against known public breach information.

14. Collect and categorise intelligence covering **domains, subdomains, IP addresses, URLs, email information, DNS records, hosting information, and threat indicators**.

15. Process the collected intelligence by removing duplicate or irrelevant information and grouping related indicators.

16. Correlate findings across multiple OSINT sources to improve confidence and reduce the possibility of treating isolated search results as confirmed threats.

17. Analyse the collected information against the defined intelligence requirements, focusing on **phishing, brand impersonation, exposed infrastructure, suspicious domains, malicious IP addresses, and other external risks**.

18. Assess potential threat-actor attack paths, including reconnaissance, information gathering, social engineering, phishing, credential theft, and potential account or financial fraud.

19. Assign an overall risk rating based on the evidence collected during the assessment.

20. Develop defensive recommendations covering **brand monitoring, email security, user awareness, continuous OSINT monitoring, attack-surface monitoring, and CTI escalation**. 

## Results and Findings

The assessment concluded that AliExpress had an overall **LOW external OSINT risk level** within the defined scope and assessment timeframe. No confirmed phishing activity, significant brand impersonation, malicious infrastructure, or significant exposed infrastructure was identified. 

Key findings included:

* **Phishing:** No confirmed AliExpress-related phishing campaign was identified.
* **Brand impersonation:** No significant confirmed fraudulent websites, social-media accounts, or other major impersonation activity was identified.
* **Infrastructure exposure:** No significant suspicious or unnecessarily exposed infrastructure was identified.
* **Domains and subdomains:** The publicly visible domain information appeared consistent with AliExpress's legitimate digital presence.
* **Email infrastructure:** No significant abnormality or suspicious email infrastructure was identified.
* **Malicious indicators:** No significant malicious or abusive indicators were identified among the investigated assets.
* **External attack surface:** The observed public footprint was large but predominantly legitimate.
* **Business impact:** No significant immediate financial, reputational, customer-trust, or regulatory impact was identified from the assessment. 

The investigation also highlighted potential future attack paths that could affect a large e-commerce organization:

* Public reconnaissance
* Domain and asset discovery
* Information gathering
* Social engineering
* Phishing
* Credential theft
* Account or financial fraud
* Look-alike domain abuse
* Brand abuse

These represent **potential scenarios**, not confirmed attacks observed during the assessment. 

Recommended security improvements include:

* Maintain continuous **brand-abuse and phishing monitoring**.
* Monitor newly registered and look-alike domains.
* Establish a formal **takedown and escalation process** for confirmed fraudulent websites and accounts.
* Maintain strong **SPF, DKIM, and DMARC** configurations.
* Monitor DMARC reports for unauthorised email-sending sources.
* Provide customer and employee **phishing-awareness training**.
* Repeat OSINT assessments regularly to identify changes in the external attack surface.
* Monitor **Shodan, VirusTotal, AbuseIPDB, MXToolbox, theHarvester, and Sublist3r** for relevant changes.
* Maintain an inventory baseline of public-facing assets.
* Monitor newly exposed services, unexpected subdomains, DNS changes, and suspicious IP reputation changes.
* Validate future indicators using multiple intelligence sources before escalation.
* Integrate validated findings into ongoing **Cyber Threat Intelligence and security operations** processes. 

The assessment is a **point-in-time OSINT assessment** and should not be interpreted as proof that AliExpress is free from cybersecurity threats. Public infrastructure and threat activity can change over time, making continuous monitoring essential. 

## Author

**Waheedah Olayiwola**

**Role:** Cyber Threat Intelligence Analyst

**Project:** OSINT-Based Threat Intelligence Assessment

**Target Organization:** AliExpress

**Industry:** Retail / E-commerce

**Cohort:** May Cohort

**Submission Date:** 11 August 2026


