# Use Cases

**UC-1: Login**
**Summary:** User logs in
**Precondition:** User is on the login page and not logged in
**Basic Course of Events:**
1. User inputs a user name and password
2. System checks if they are valid
3. If identification is valid then user is redirected to dashboard 
**Alternative Paths:**
1. At step 3 id identification is invalid then user is notified by popup

**UC-2: Add configuration**
User clicks add button. User inputs information. User clicks save. Configuration is saved.

**UC-3: Edit Configuration**
**Summary:** User edits configuration
**Precondition:** User is on the configuration page
**Basic Course of Events:**
1. User clicks edit button next to configuration in table (or edit button on current configuration box)
2. The edit window appears
3. User edits fields
4. User clicks save
5. Configuration is updated

**UC-4: Delete Configuration**
User clicks delete button next to configuration in table. Confirmation prompt is shown to user to confirm deletion. User clicks ok. Configuration is deleted.
