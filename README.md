# FirstLap AI

[Original OPC submission (ZIP)](FirstLap-AI-OPC-Source.zip) · [Latest verified update v9 (ZIP)](FirstLap-AI-Verified-Update-2026-12-20-v9.zip) · [Shared Brain access update v8 (ZIP)](FirstLap-AI-Shared-Brain-Access-2026-12-20-v8.zip) · [Button styles update v7 (ZIP)](FirstLap-AI-Button-Styles-2026-12-20-v7.zip) · [Button feedback update v6 (ZIP)](FirstLap-AI-Button-Feedback-2026-12-20-v6.zip) · [Interface update v5 (ZIP)](FirstLap-AI-Interface-Update-2026-12-20-v5.zip) · [Demo update v4 (ZIP)](FirstLap-AI-Demo-Update-2026-12-20-v4.zip) · [Demo update v3 (ZIP)](FirstLap-AI-Demo-Update-2026-12-20-v3.zip) · [Demo update v2 (ZIP)](FirstLap-AI-Demo-Update-2026-12-20-v2.zip) · [Demo update v1 (ZIP)](FirstLap-AI-Demo-Update-2026-12-20.zip) · [Open the hosted demo](https://firstlap-ai-dashboard.onrender.com/) · [Create a demo account](https://firstlap-ai-dashboard.onrender.com/join)

FirstLap is an independent robotics software diagnostics prototype by Abdessamad El Edrissi. It is not affiliated with Tianbot.

- **Hosted demo:** https://firstlap-ai-dashboard.onrender.com/ · **Create a test account:** https://firstlap-ai-dashboard.onrender.com/join
- Judges can create a normal account without an invitation. The hosted demo uses simulation and isolated sample records, not a live robot or a shared admin account.
- See the included README for the local ROS Noetic/Ubuntu 20.04 workflow. In WSL, enter the extracted folder, run `bash install_firstlap.sh` and then `bash start_firstlap.sh`. Use the loopback URL printed by the launcher.
- The Assistant supports English, French, Arabic, Simplified Chinese and Russian. Routine help does not use credits. Hosted AI uses a server-side key with a shared ¥10 cap. Setup Report, Error Message, or both can be diagnosed. Only fixed topic labels, never raw reports or logs, go to the hosted AI diagnostic helper.
- The optional TianRacer mesh and poster are excluded from this source snapshot; the public hosted demo still has the interactive viewer. Get the ROS/Gazebo dependencies directly from [Tianbot](https://github.com/tianbot/tianracer) and see `ROBOT_SOURCES.md`. Upstream redistribution is not implied. This snapshot contains no private Git history, production data, credentials or API keys.
- Release reference: hosted source revision `cd57f34`. Prototype and simulations, not physical-hardware certification.

No deployment credentials are part of this repository. Public source visibility does not grant a license for third-party assets; see each upstream project’s terms.

## Demo update · 20 December 2026

The live demo now offers six sample inputs from **New diagnosis → Try a sample**. The three new reports cover a missing ROS Noetic installation, an unbuilt workspace, and an unsourced ROS environment. The six buttons use the FirstLap theme, adapt to mobile, and populate the form without submitting it. The original competition archive above is unchanged.

### Demo update v2

The two Shared Brain demo cards and their descriptions now follow the interface language. This version retains the six diagnosis samples and includes the hosted sign-in form startup and deferred 3D loading changes. Previous downloads are preserved.


## Demo update v3

The hosted dashboard reuses versioned scripts after sign-in and avoids duplicate startup account requests. Password verification and account permissions are unchanged. The original OPC ZIP and earlier update ZIPs are still available above.

## Demo update v4

Guided Repair opens the signed-in demo workbench. Preview a sample controller failure, simulate recovery, and review the result. No robot is connected and no commands are run.

## Interface update v5

Connect a robot separates real ROS connections in the local application from the optional hosted simulation. Full Health Scan appears after connection. Shared Brain sample submissions retain the entered solution and evidence and stay isolated by account. The original OPC snapshot is unchanged.

## Button feedback v6

The last activated dashboard control remains blue, including in Robot Connection and Shared Brain. Disabled states and connection results are unchanged.

## Button styles v7

Primary actions have a steady deep-blue style. Secondary buttons show blue feedback while pressed without keeping a general last-click highlight. All other application behavior is unchanged.

## Shared Brain access v8

Public accounts can open the [Shared Brain overview](https://firstlap-ai-dashboard.onrender.com/shared-brain) directly, including when signing in. Example knowledge and reviews do not expose private records.

## Verified update v9

Latest testable source bundle: Gazebo identity and scan state, reviewed cross-account Shared Brain summaries, official Clone/Build diagnosis, and a robot connection guide. Local Gazebo and isolated PostgreSQL tests passed; no test on physical hardware is claimed. The original OPC file and earlier versions remain available.
