# shadowman_demo_lane

Detailed guide can be found here: https://shadowman-lab.github.io/Shadowman-Demos/eda-ssa-guide.html

Reservable, auto-named Datadog, Dynatrace, or LogicMonitor demo hosts for shadowman, kept on a separate
"demo lane" so nothing in the existing Datadog, Dynatrace, or LogicMonitor setup changes. There is no need to change the rulebook activations, since the naming convention of the VM handles that.
Every object in the demo lane uses the existing name plus the suffix `_v2`.

| Existing object | Demo lane object |
| --- | --- |
| Datadog tag `env:shadowman` | `env:shadowman_v2` |
| Datadog webhook `EDA_Webhook` | `EDA_Webhook_v2` |
| Monitor "Web Server is Down" | "Web Server is Down_v2" |
| Monitor "CPU Load is high" | "CPU Load is high_v2" |
| (no copy) "Host not reporting data" | none, so deleted demo hosts raise no alert |
| AAP event stream "Datadog" (Infrastructure) | "Datadog_v2" or "Dynatrace_v2" (Infrastructure)  |
| Credential "Datadog Token" and "Job Survey" | "Datadog Token_v2" and "Dynatrace OneAgent_v2" |
| Job template 842 "Install and Configure Datadog Agent" and JT 950 "Install and Configure Dynatrace OneAgent" | "EDA Demo Host Install Monitoring Agent" |
| Five rulebooks on event stream "Datadog" and "Dynatrace" | one rulebook `rulebooks/datadog_v2.yml`, activation "Datadog_v2" and rulebooks/dynatrace_v2.yml, activation "Dynatrace_v2" |

Host names are not suffixed: `<user>-<MMDD>-<flow>-<tool>.shadowman.dev`
(hyphens, because underscores are not valid in DNS host names).

## Monitoring tool: Datadog, Dynatrace, or LogicMonitor (Dec 2026)

The build workflow "EDA Demo Host Build" takes an optional `monitoring_tool`
(datadog, dynatrace, or logicmonitor, default datadog). The tool is the last
part of the host name: `<user>-<MMDD>-<flow>-<tool>.shadowman.dev`.

| File | Purpose |
| --- | --- |
| `vars/demo_lane.yml` | Host name pattern, tools, and the demo flows each tool offers. Every playbook that checks a host name loads it. |
| `playbooks/demo_host_agent_install_v2.yml` | Installs the Datadog agent or the Dynatrace OneAgent, or registers the host as a LogicMonitor device, by host name (job template "EDA Demo Host Install Monitoring Agent"). |
| `playbooks/demo_host_agent_remove_v2.yml` | Removes either agent, or deregisters the LogicMonitor device, before the VM is deleted. |
| `rulebooks/dynatrace_v2.yml` | Rules for Dynatrace demo hosts on event stream `Dynatrace_v2`: all five flows, including ao disk (activation extra variables ao_webhook_path and ao_webhook_path_disk). |
| `rulebooks/logicmonitor_v2.yml` | Rules for LogicMonitor demo hosts on event stream `LogicMonitor_v2`: same scenario coverage as the other two tools (Web Application Down, High CPU, ao-only Disk Usage), same activation extra variables. |

Dynatrace demo hosts join host group `shadowman` and carry the tag
`shadowman_v2`. Dynatrace workflow "Shadowman EDA Workflow V2" sends their
problems to event stream `Dynatrace_v2`; the shared workflow excludes the tag.

LogicMonitor is agentless: instead of installing anything on the host, the
install playbook registers it as a device against the existing Collector
(resolving the configured host group name to an ID via the LogicMonitor API)
and triggers Active Discovery so filesystem data starts flowing immediately;
the remove playbook looks the device up by name and deletes it. Credentials
`LogicMonitor API Token_v2` (account, API token, Collector ID, host group
name) and `LogicMonitor SSH Credentials_v2` (SSH user/password, read by the
device's `ssh.user`/`ssh.pass` custom properties) are both required on the
install and remove job templates.

## Phase 1 setup, in order

### 1. AAP: credential and event stream (tracker step A17)
1. Automation Decisions > Infrastructure > Credentials > Create credential
   - Name: `Datadog Token_v2` or `Dynatrace Token_v2`
   - Organization: `Infrastructure`
   - Credential type: Token Event Stream
   - Token: generate a new random value; keep it for step 2
   - HTTP header key: `Authorization`
2. Automation Decisions > Event Streams > Create event stream
   - Name: `Datadog_v2` or `Dynatrace_v2`
   - Organization: `Infrastructure`
   - Event stream type: Token Event Stream
   - Credential: `Datadog Token_v2` or `Dynatrace Token_v2`
   - Leave **Test mode** on for now.
3. Copy the event stream URL.

### 2. EDA: webhook and monitors (tracker step A16)
1. Integrations > Webhooks > New: name `EDA_Webhook_v2`, URL = the `Datadog_v2`
   event stream URL, payload identical to `EDA_Webhook`, custom header
   `{"Authorization": "<token from step 1>"}`.
2. Create the two monitors in `datadog/monitors_v2.json` (Monitors > New monitor >
   Import monitor from JSON), one at a time.
3. Send a test notification from the webhook page and confirm the event shows in
   `Datadog_v2` test mode. Then turn test mode off.

### 3. AAP: agent install copy (tracker step A18)
1. Credential type `Datadog API Key_v2` (Organization-independent):
   - Input: `{"fields":[{"id":"api_key","label":"Datadog API key","type":"string","secret":true}],"required":["api_key"]}`
   - Injector: `{"extra_vars":{"datadog_api_key":"{{ api_key }}"}}`
2. Credential `Datadog API Key_v2` of that type in Infrastructure, holding the
   same API key job template 842 uses today.
3. Project `EDA Demo Lane` in Infrastructure, pointing at
   `https://github.com/shadowman-lab/Ansible-EDA-Demo-Lane`.
4. Job template `Install and Configure Datadog Agent_v2`: copy of 842 settings
   (inventory Shadowman Production, same execution environment, become on,
   Ansible Linux Service Account), project `EDA Demo Lane`, playbook
   `playbooks/datadogagentinstall_v2.yml`, credentials add `Datadog API Key_v2`,
   **no extra variables**, prompt on launch for Variables (for `vm_name`).
   Job template 842 is not changed.

### 4. AAP: demo rulebook and activation (tracker step A19)
1. EDA project `EDA Demo Lane` (Infrastructure), same repository.
2. Rulebook activation `Datadog_v2`:
   - Organization: Infrastructure
   - Rulebook: `datadog_v2.yml`
   - Source mapping: "Listen for alerts from Datadog v2" -> event stream `Datadog_v2`
   - Extra variables: `ao_webhook_path: c8c4e8c2-9a00-4ee2-a1cc-03c5f87a6798`
   - Decision environment and AAP credential: the same ones activation 46
     "Datadog Events to AO" uses (open it and copy them)
   - Restart policy: on failure

## Demo Flow Options

1. AO
  - Uses Automation Orchestrator to respond to EDA events
2. classic
  - Uses EDA without any use of AI
3. ai
  - Uses AI for RCA and the Automation Coding Assistant to create a playbook for the EDA Demo - Break HTTPD job
4. aimcp
  - Uses AI for RCA and expects the user to use the GitHub and AAP MCP servers to respond to EDA Demo - Break HTTPD job
4. snowlogs
  - Uses EDA and AAP to gather logs that are uploaded to the SNOW incident ticket
