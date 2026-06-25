This project is a hands-on cybersecurity lab using Wazuh to detect Windows failed login activity. I deployed Wazuh with Docker, installed the Wazuh Agent on a Windows endpoint, confirmed that the endpoint was active in the dashboard, generated failed login attempts, and verified that Windows Event ID 4625 was collected and displayed in Wazuh Threat Hunting.

The goal of this lab was to practice a basic SOC Tier 1 workflow: validate the agent, generate a security event, search for the alert in the SIEM, review the event details, and understand what the alert means. The failed login was intentionally generated using a fake username to simulate an authentication failure caused by an unknown user or bad password.

This lab helped me practice Windows log analysis, Wazuh agent monitoring, SIEM alert review, and basic incident triage. In a real environment, repeated failed login events could indicate a mistyped password, a misconfigured service, password spraying, brute force activity, or an unauthorized access attempt.

The screenshots below show the full detection flow from the Windows endpoint to the Wazuh Dashboard.

![Wazuh Agent and Containers Running](screenshots/01-wazuh-agent-and-containers-running.png)

![Agent Active in Wazuh Dashboard](screenshots/02-agent-active-dashboard.png)

![Windows Event 4625 Generated](screenshots/03-windows-event-4625-generated.png)

![Wazuh Threat Hunting 4625 Detection](screenshots/04-wazuh-threat-hunting-4625.png)

![Wazuh Event 4625 Details](screenshots/05-wazuh-event-4625-details.png)

![Wazuh Rule 60122 Logon Failure](screenshots/06-wazuh-rule-60122-logon-failure.png)
