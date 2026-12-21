# NexaShield SOC/SOAR Security Automation Lab

A hands-on cybersecurity engineering project developed
by NexaShield Group LLC.

## Project Overview

This controlled security lab demonstrates the integration
of Wazuh SIEM, Windows Sysmon telemetry, Linux security
monitoring, Wazuh Active Response, and n8n automation.

## Demonstrated Capabilities

- Windows and Linux endpoint monitoring
- Brute-force authentication attack detection
- Wazuh SIEM alert correlation
- Automated Windows firewall containment
- Linux firewall-drop Active Response
- n8n security event processing
- Automated SOC incident email notifications
- Security monitoring dashboards

## Technologies

Wazuh SIEM | Sysmon | Linux | Windows | n8n |
OpenSearch | Python | Bash

## Security Notice

All demonstrations were conducted in controlled
laboratory environments.

Sensitive infrastructure configurations, credentials,
webhook URLs, and private security details are excluded.

## Website

https://nshieldcyberdefense.com
## SOC/SOAR Lab Evidence

The following screenshots document security monitoring,
threat detection, automated containment, and incident
notification workflows developed and tested in the
NexaShield controlled cybersecurity laboratory.

### 1. Security Monitoring & Threat Visibility

Wazuh SIEM provides centralized visibility into security
events, authentication failures, and suspicious activity
across monitored endpoints.

![Security Monitoring](screenshots/security-monitoring.png)

### 2. Windows Automated Threat Detection & Response

Wazuh SIEM detects repeated Windows authentication failures,
correlates suspicious activity, and triggers configured
Windows firewall containment through Wazuh Active Response.

![Windows Detection and Response](screenshots/windows-detection-response.png)

### 3. Linux Threat Detection & Automated Containment

Wazuh detects suspicious SSH authentication activity and
records automated Linux firewall blocking and unblocking
actions through Active Response.

![Linux Active Response](screenshots/linux-active-response.png)

### 4. Security Orchestration & Automated Notification

The NexaShield n8n workflow receives security events through
a webhook, evaluates configured conditions, prepares incident
information, and sends automated security notifications.

![n8n SOAR Workflow](screenshots/n8n-soar-workflow.png)

### 5. Cross-Platform SOC Incident Notifications

Automated incident notification examples demonstrate how
Windows and Linux security events are processed through n8n
to generate reports containing incident details, affected
endpoints, and reported containment status.

![Cross-Platform Incident Notifications](screenshots/cross-platform-incident-notifications.png)

---

**Security Notice:**

All demonstrations were conducted in controlled laboratory
environments. These examples do not represent customer
production deployments or a continuously staffed SOC.
