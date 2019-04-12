# User wants

* Incubator must reach and maintain stable temperature requirements
* Must be accessible and controllable online through a web browser
* Accessible on desktop/phone/tablet
* Must be able to successfully hatch various exotic and common livestock
* Easy to use with simple UI
* Display live temperature and humidity
* Display graph of temperature/humidity changes over time
* Able to save and use preset configurations for incubating

# Use Cases

### **UC-1: Login**

**Summary:** User logs in

**Precondition:** User is on the login page and not logged in

**Basic Course of Events:**

1. User inputs a user name and password
2. System checks if they are valid
3. If identification is valid then user is redirected to dashboard 

**Alternative Paths:**

1. At step 3 id identification is invalid then user is notified by popup

### **UC-2: Add configuration**

**Summary:** User adds configuration

**Precondition:** User is on the configuration page

**Basic Course of Events:**

1. User clicks add configuration button
2. User inputs information
3. User clicks save
4. Configuration is saved

**Alternative Paths:**

1. At step 3 if user has not completed all required fields then they are notified to fill them out

### **UC-3: Edit Configuration**

**Summary:** User edits configuration

**Precondition:** User is on the configuration page

**Basic Course of Events:**

1. User clicks edit button next to configuration in table (or edit button on current configuration box)
2. The edit window appears
3. User edits fields
4. User clicks save
5. Configuration is updated

### **UC-4: Delete Configuration**

**Summary:** User deletes configuration

**Precondition:** User is on the configuration page

**Basic Course of Events:**

1. User clicks delete button next to configuration in table
2. Confirmation prompt is shown to user to confirm deletion
3. User clicks OK
4. Configuration is deleted



# User Stories:
* As a user I want to be able to see the temperature and humidity of the incubator over a time frame
* As a user I want to be able to save a configuration to be able to use later

