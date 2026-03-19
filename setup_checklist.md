# Setup Checklist

Step-by-step guide to deploy the Recruitment Action Center in your own Microsoft 365 environment.

---

## Prerequisites

- [ ] Microsoft 365 account with Power Apps and Power Automate licenses (standard — no premium connectors required)
- [ ] A SharePoint Online site where you can create lists (e.g., your OneDrive or a team site)
- [ ] Permissions to create Power Apps and Power Automate flows in your environment

---

## Step 1 — Create the SharePoint Lists

You need four SharePoint lists. Create them on a single SharePoint site (or your OneDrive for Business personal site). The names must match exactly.

### 1.1 Recruitment Tracking

> This is the main list. Each row is a candidate.

| Column Display Name | Internal Name | Column Type | Required | Notes |
|---------------------|---------------|-------------|----------|-------|
| Candidate Name | CandidateName | Single line of text | Yes | Also used as the primary display field |
| Email Address | EmailAddress | Single line of text | Yes | Candidate's email |
| CandidateLocation | CandidateLocation | Single line of text | No | City/state or remote |
| Status | Status | Choice | No | Suggested values: `New`, `Screening`, `Interview Scheduled`, `Offer Extended`, `Hired`, `Declined`, `Withdrawn` |
| Date Received | DateReceived | Date | No | When the candidate was added |
| Notes | Notes | Multiple lines of text | No | Free-form notes |
| RecruiterName | RecruiterName | Choice | No | Name of the assigned recruiter. Add your recruiter names as choice values |
| Job Requisition | JobRequisition | Lookup *or* Choice | No | References the **Job Requisitions** list. If using Choice, add your requisition titles as values |
| Task Order | TaskOrder | Choice | No | Contract task order name |
| LCAT | LCAT | Choice | No | Labor Category (e.g., `Software Engineer`, `Project Manager`) |
| Task Order Award Status | TaskOrderAwardStatus | Choice | No | e.g., `Awarded`, `Pending`, `Not Awarded` |
| Attachments | (built-in) | Attachments | No | Enable attachments on the list (on by default). Used to store resumes |

### 1.2 Interviewers

> People who can be selected as interviewers or team leads.

| Column Display Name | Internal Name | Column Type | Required | Notes |
|---------------------|---------------|-------------|----------|-------|
| Title | Title | Single line of text | Yes | Full name of the interviewer (built-in Title column) |
| PrimaryEmail | PrimaryEmail | Single line of text | Yes | Main email address |
| SecondaryEmail | SecondaryEmail | Single line of text | No | Optional second email (e.g., gov email) |

### 1.3 RecruitersList

> Recruiter contact information used by the flow to route emails.

| Column Display Name | Internal Name | Column Type | Required | Notes |
|---------------------|---------------|-------------|----------|-------|
| Title | Title | Single line of text | Yes | Recruiter's full name (built-in Title column) |
| Email | Email | Single line of text | Yes | Recruiter's email address |

### 1.4 Job Requisitions

> Available job openings that candidates can be mapped to.

| Column Display Name | Internal Name | Column Type | Required | Notes |
|---------------------|---------------|-------------|----------|-------|
| Title | Title | Single line of text | Yes | Job requisition title or ID (built-in Title column) |

> **Tip:** You can add additional columns to Job Requisitions (e.g., Department, Location, LCAT) as needed. The app only reads the Title field.

---

## Step 2 — Import the Power Automate Flow

1. Go to [Power Automate](https://make.powerautomate.com)
2. Click **My flows** → **Import** → **Import Package (Legacy)**
3. You cannot directly import the `definition.json` from this repo as a package. Instead:
   - **Option A (Recommended):** Manually create a new **Instant cloud flow** with a **PowerApps (V2)** trigger, then recreate the logic using `PowerAutomate/flow_definition/definition.json` as a reference
   - **Option B:** If you exported a `.zip` package from your environment, import that directly

### 2.1 Flow Trigger Parameters

The flow expects these parameters from Power Apps (all strings):

| Parameter | Description |
|-----------|-------------|
| `Purpose` | The action type (e.g., "Schedule a Teams Interview") |
| `CandidateID` | SharePoint list item ID |
| `CandidateName` | Candidate's full name |
| `CandidateEmail` | Candidate's email address |
| `InterviewDateTime` | Date/time for interview (blank if not scheduling) |
| `AttendeeEmails` | Semicolon-separated interviewer emails |
| `RecruiterName` | Assigned recruiter's name |
| `JobRequisition` | Job req title |
| `TaskOrder` | Task order name |
| `LCAT` | Labor category |
| `FeedbackBody` | Feedback text (for feedback action) |
| `Salary` | Salary amount (for offer action) |
| `StartDate` | Estimated start date (for offer action) |
| `Contingencies` | Contingency text (for offer action) |
| `Supervisor` | Supervisor name (for offer action) |
| `TaskOrderAwardStatus` | Award status value |
| `CandidateLocation` | Candidate's location |
| `TeamLeadEmails` | Semicolon-separated team lead emails |

### 2.2 Update Connection References

After creating the flow, update these connections:

- [ ] **SharePoint** — sign in with an account that has access to the site where you created the lists
- [ ] **Office 365 Outlook** — sign in with the account that will send emails
- [ ] **Microsoft Teams** — sign in with an account that can create Teams meetings

### 2.3 Replace Placeholder Values in the Flow

Search the flow definition for these placeholders and replace them with your values:

| Placeholder | Where to Find Your Value |
|-------------|--------------------------|
| `YOUR_TENANT-my.sharepoint.com` | Your SharePoint domain (e.g., `contoso-my.sharepoint.com`) |
| `YOUR_USER_PATH` | Your OneDrive user path (e.g., `john_doe_contoso_com`) |
| `YOUR_RECRUITMENT_TRACKING_LIST_ID` | SharePoint list settings → List ID (GUID) |
| `YOUR_INTERVIEWERS_LIST_ID` | SharePoint list settings → List ID (GUID) |
| `YOUR_RECRUITERS_LIST_ID` | SharePoint list settings → List ID (GUID) |
| `YOUR_JOB_REQUISITIONS_LIST_ID` | SharePoint list settings → List ID (GUID) |

> **How to find a SharePoint list GUID:** Open the list → click the gear icon → **List settings** → look at the URL. The `List=` parameter contains the GUID (URL-encoded).

---

## Step 3 — Import the Power App

1. Go to [Power Apps](https://make.powerapps.com)
2. Click **Apps** → **Import canvas app**
3. Upload `PowerApp/app/RecruitmentActionCenter.msapp`
4. During import, you will be prompted to set up connections:
   - [ ] **SharePoint** — connect to the site with your lists
   - [ ] **Power Automate Management** — sign in
   - [ ] **Logic flows** — sign in

### 3.1 Reconnect Data Sources

After import, open the app in **Edit** mode:

1. In the left panel, click the **Data** icon (cylinder)
2. Remove any broken data source connections
3. Re-add each SharePoint list by clicking **Add data** → **SharePoint** → select your site → select each list:
   - [ ] Recruitment Tracking
   - [ ] Interviewers
   - [ ] RecruitersList
   - [ ] Job Requisitions

### 3.2 Reconnect the Power Automate Flow

1. In the app editor, select the **btnSubmit** button on Screen1
2. In the **OnSelect** property, find the `'APP-RecruitmentActionsHandler'.Run(...)` call
3. If the flow connection is broken, click **Action** → **Power Automate** in the top menu
4. Remove the old flow reference and add your newly created flow
5. Update the `.Run()` call to match your flow's name

### 3.3 Replace Placeholder Values in the App

If you see `YOUR_*` placeholder values in data source configurations:

| Placeholder | Replace With |
|-------------|-------------|
| `YOUR_TENANT-my.sharepoint.com/personal/YOUR_USER_PATH` | Your SharePoint site URL |
| `YOUR_RECRUITMENT_TRACKING_LIST_ID` | Your Recruitment Tracking list GUID |
| `YOUR_INTERVIEWERS_LIST_ID` | Your Interviewers list GUID |
| `YOUR_RECRUITERS_LIST_ID` | Your RecruitersList GUID |
| `YOUR_JOB_REQUISITIONS_LIST_ID` | Your Job Requisitions list GUID |

---

## Step 4 — Test End-to-End

### Test Data Setup

- [ ] Add at least one interviewer to the **Interviewers** list
- [ ] Add at least one recruiter to the **RecruitersList**
- [ ] Add at least one job requisition to **Job Requisitions**
- [ ] Add a test candidate to **Recruitment Tracking** (or use the app's "Add New Candidate" screen)

### Test Each Action

| # | Test Case | Expected Result |
|---|-----------|-----------------|
| 1 | Select candidate → "Send candidate Resume to team lead" → select lead(s) → Run Action | Email with resume attachment sent to selected team lead(s) |
| 2 | Select candidate → "Request Interview Time" → Run Action | Email sent to candidate requesting availability |
| 3 | Select candidate → "Schedule a Teams Interview" → pick date/time/interviewers → Run Action | Teams meeting created; invite sent to candidate and interviewers |
| 4 | Select candidate → "Send Feedback to Recruiters" → enter feedback → Run Action | Feedback email sent to the candidate's assigned recruiter |
| 5 | Select candidate → "Send Offer information to Recruiter" → fill salary/start date/contingencies/supervisor → Run Action | Offer details email sent to recruiter |
| 6 | Select candidate → "Send EOD Request" → Run Action | Entry on Duty request email sent with candidate details |

### Troubleshooting

- **Flow fails with 404:** The SharePoint site URL or list GUID is incorrect. Double-check the placeholder replacements.
- **"No data" in dropdowns:** The data source connection is broken. Re-add the SharePoint lists in the app editor.
- **Emails not sending:** Check the Office 365 Outlook connection in Power Automate. The signed-in account must have a mailbox.
- **Teams meeting not created:** Ensure the Teams connection is active and the signed-in user has a Teams license.

---

## Optional Enhancements

- Add a **SharePoint document library** instead of list attachments for larger resume files
- Add **approval workflows** before sending offer information
- Add a **dashboard screen** showing candidate pipeline counts by status
- Replace hardcoded action list with a SharePoint list for dynamic action management
