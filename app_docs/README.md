## Description

The Threat Intelligence Detections Enrichment app is a no-code sample application built on CrowdStrike's Foundry platform. It demonstrates how developers can enhance Falcon's endpoint detection capabilities by integrating additional threat intelligence data directly into the user interface.

### Features

- Integrates data from two Falcon API endpoints:
  - Malware API
  - Indicators of Compromise (IOC) API
- Adds a custom widget to the endpoint detections screen
- Provides enriched threat intelligence without requiring users to navigate away
- Built entirely using no-code capabilities in Foundry

![The Threat intelligence analysis extension in a detection's side panel, with the file hash, path, and malware family for the detected file](threat-intelligence-analysis.png)

## Prerequisites

- **Falcon Foundry, Falcon Insight, Falcon Next-Gen SIEM, or Charlotte Agentic SOAR.** Any one of these [lets you install Falcon Foundry apps](https://docs.crowdstrike.com/access?ft:originId=y3b1305d). The base [execution entitlement tier](https://docs.crowdstrike.com/access?ft:originId=oe5fed33) includes 10,000 action executions a month.
- **A Falcon API client.** The app reads malware and IOC data through an API integration, so at install time you enter the API base URL (for example, `api.us-2.crowdstrike.com`) and the client ID and secret of an API client you create in **Support and resources > API clients and keys**. Give that client `malquery:read` for MalQuery file metadata and `ioc:read` and `iocs:read` for IOC lookups.
- **Scopes.** The app itself requests no API scopes. Everything it reads goes through the API client above.
- **Roles.** Installing needs App User, App Developer, or Falcon Administrator. The app defines no roles of its own, so anyone in your CID who can view detections sees the extension once it's installed.
