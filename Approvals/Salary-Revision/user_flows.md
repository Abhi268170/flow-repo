# Salary Revision User Flows

This section documents the primary interactive flows required to finalize a salary update.

## Primary User Flows
1. **Handling Missing Setup Parameters (Current default flow):**
   - User navigates to **Approvals** > **Salary Revision**.
   - The application detects that the core Pay Schedule is missing.
   - User reads the prompt and clicks **Complete Setup**.
   - The application explicitly redirects the user to **Settings > Pay Schedule** to resolve the block.
2. **Reviewing Pending Increases:**
   - User reviews the queue of pending revision requests.
   - User cross-references "Original CTC" versus proposed "Revised CTC".
   - User confirms the "Effective Date" does not conflict with already processed historical runs.
   - User authorizes the transaction by clicking **Approve** (commits changes to the master record) or **Reject** with an explanatory note.
