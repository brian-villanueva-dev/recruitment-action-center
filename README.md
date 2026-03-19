# Recruitment Action Center

**A Power Apps + Power Automate solution that centralizes recruitment workflows** — scheduling interviews, routing resumes, collecting feedback, and sending offer details — into a single app backed by SharePoint Lists.

## The Problem

Recruitment coordinators juggle multiple disconnected steps: emailing resumes to team leads, scheduling Teams interviews with multiple attendees, collecting interviewer feedback, and routing offer information to recruiters. Each action lives in a different tool (Outlook, Teams, SharePoint), and nothing ties them together.

## The Fix

A **Power Apps canvas app** that lets the user select a candidate, pick an action, and hit one button. A **Power Automate cloud flow** handles the routing — building email bodies, creating Teams meetings, pulling attachments, and notifying the right people — all driven by SharePoint Lists as the data layer.

## Screenshots

### Power App — Main Screen (Offer View)
![Main screen with offer fields visible](screenshots/screen1-main.png)

### Power App — Schedule Interview View
![Main screen with interview scheduling fields](screenshots/screen1-schedule-interview.png)

### Power App — Add New Candidate
![Add New Candidate form](screenshots/screen2-add-candidate.png)

### Power Automate — Flow Overview
![Flow editor showing full switch/case structure](screenshots/flow-overview.png)

### SharePoint — Lists Overview
![SharePoint site contents showing all four lists](screenshots/sharepoint-lists.png)


## Architecture

```
┌─────────────────────────┐
│   Power Apps Canvas App │
│  "Recruitment Action     │
│       Center"            │
└───────────┬─────────────┘
            │ Triggers (via button)
            ▼
┌─────────────────────────┐
│   Power Automate Flow   │
│  "APP - Recruitment      │
│   Actions Handler"       │
└───────────┬─────────────┘
            │ Switch on action type
            ▼
   ┌────────┼────────┐
   │        │        │
   ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│ Send │ │Create│ │ Send │  ... and 3 more
│Resume│ │Teams │ │Offer │
│  to  │ │Mtg + │ │Info  │
│Leads │ │Invite│ │      │
└──────┘ └──────┘ └──────┘
            │
            ▼
┌─────────────────────────┐
│    SharePoint Lists     │
│  ├─ Recruitment Tracking│
│  ├─ Interviewers        │
│  ├─ RecruitersList      │
│  └─ Job Requisitions    │
└─────────────────────────┘
```

## What the App Does

The user selects a candidate from a dropdown (sourced from the **Recruitment Tracking** list) and chooses one of six actions:

| Action | What Happens |
|--------|-------------|
| **Send candidate Resume to team lead** | Emails the candidate's resume (SharePoint attachment) to selected team lead(s) |
| **Request Interview Time** | Sends the candidate an email asking for preferred interview availability |
| **Schedule a Teams Interview** | Creates a Teams meeting with the candidate and selected interviewers at the chosen date/time |
| **Send Feedback to Recruiters** | Sends interviewer feedback text to the candidate's assigned recruiter(s) |
| **Send Offer information to Recruiter** | Sends salary, start date, contingencies, and supervisor info to the recruiter |
| **Send EOD Request** | Sends an Entry on Duty request with candidate details and attachments |

A second screen (**Add New Candidate**) provides a form to add new candidates directly to the Recruitment Tracking list.

## Stack

| Component | Service |
|-----------|---------|
| Frontend | Power Apps Canvas App (Classic) |
| Backend / Automation | Power Automate Cloud Flow |
| Data Layer | SharePoint Online Lists (4 lists) |
| Email | Office 365 Outlook connector |
| Meetings | Microsoft Teams connector |
| Hosting | Microsoft Power Platform |

## Repo Contents

```
recruitment-action-center/
├── README.md                          ← You are here
├── setup_checklist.md                 ← Step-by-step setup & MS Lists creation guide
├── .gitignore
├── PowerApp/
│   ├── manifest.json                  ← Package manifest (scrubbed)
│   └── app/
│       ├── RecruitmentActionCenter.msapp  ← Importable Power App package
│       ├── app_metadata.json          ← App configuration metadata
│       ├── identity.json              ← Control identity map
│       └── logoSmallFile              ← App icon
└── PowerAutomate/
    ├── manifest.json                  ← Flow package manifest
    └── flow_definition/
        ├── definition.json            ← Full flow definition (scrubbed)
        ├── connectionsMap.json        ← Connection reference map
        └── apisMap.json               ← API connector references
```

## Setup

Detailed instructions are in [`setup_checklist.md`](setup_checklist.md). High-level steps:

1. **Create the SharePoint Lists** — four lists with specific columns (schema provided in the checklist)
2. **Import the Power Automate Flow** — update connection references and SharePoint site URLs
3. **Import the Power App** — connect to your SharePoint lists and link the flow
4. **Replace placeholder values** — swap `YOUR_*` tokens with your environment-specific IDs
5. **Test end-to-end** — verify each of the six actions

## Design Decisions

**SharePoint Lists over Dataverse** — keeps the solution within standard Microsoft 365 licensing. No premium connectors needed for the core data layer.

**Single flow with a switch** — rather than six separate flows, one flow handles all actions via a switch on the `Purpose` parameter. This keeps the Power App simple (one `Run` call) and makes the flow easier to maintain.

**Classic Canvas App controls** — chosen for broader compatibility and straightforward form/data card customization. Modern controls can be swapped in if preferred.

**Hardcoded action list in dropdown** — the six action types are defined in the app rather than a list, since they map 1:1 to flow logic. Adding a new action means updating both the app dropdown and the flow switch.

## Built By

Brian Villanueva — Business Systems Architect
[GitHub](https://github.com/brian-villanueva-dev) | [LinkedIn](https://www.linkedin.com/in/brian-villanueva-tech)
