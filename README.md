# algohire-qa-assessment2
QA Engineer Take-Home Assessment - Website, API and SQL Testing


BUG REPORT 


# Bug 1: Duplicate Room Numbers Are Allowed

**Module:** Admin → Rooms

**Severity:** High

**Test Steps:**
1. Log in to the admin panel.
2. Navigate to Rooms.
3. Enter an existing room number (e.g. 102).
4. Enter the remaining room details.
5. Click Create.

**Actual Result:**
The system creates another room with the same room number.

**Expected Result:**
The system should prevent duplicate room numbers and display an appropriate validation message.

**Status:** Open


# Bug 2: Room Number Field Accepts Alphabetic Characters

**Module:** Admin → Rooms

**Severity:** High

**Test Steps:**
1. Open the Rooms section.
2. Enter alphabetic characters in the Room Number field.
3. Fill in the remaining details.
4. Click Create.

**Actual Result:**
The system creates a room even when alphabetic characters are entered in the room number field.

**Expected Result:**
The room number field should accept only valid numeric room numbers and reject alphabetic characters.

**Status:** Open


# Bug 3: Room Can Be Created Without Amenities

**Module:** Admin → Rooms

**Severity:** Medium

**Test Steps:**
1. Open Rooms.
2. Enter a valid room number.
3. Select a room type and enter a price.
4. Do not select any amenities.
5. Click Create.

**Actual Result:**
The room is successfully created without selecting any amenities.

**Expected Result:**
If amenities are mandatory, the system should prevent submission and display a validation message.

**Status:** Open

# Bug 4: Today Button Does Not Navigate to Current Date

**Module:** Admin → Report / Booking Calendar

**Severity:** Medium

**Test Steps:**
1. Open the booking calendar.
2. Navigate to a different month.
3. Click the Today button.

**Actual Result:**
The calendar does not navigate to or highlight the current date.

**Expected Result:**
The Today button should navigate to the current month and clearly highlight today's date.

**Status:** Open
# Bug 5: Bookings Disappear After Refreshing Calendar

**Module:** Admin → Report / Booking Calendar

**Severity:** Critical

**Test Steps:**
1. Open the booking calendar.
2. Check an existing booking.
3. Refresh the browser page.
4. Check the calendar again.

**Actual Result:**
Previously displayed bookings are no longer visible after refreshing.

**Expected Result:**
All saved bookings should remain visible after refreshing the calendar.

**Status:** Open

# Bug 6: B&B Name Does Not Update After Submission

**Module:** Admin → Branding

**Severity:** High

**Test Steps:**
1. Open the Branding section.
2. Change the B&B name.
3. Click Submit.
4. Navigate to the homepage and check the name.

**Actual Result:**
The updated B&B name is not reflected after submission.

**Expected Result:**
The updated B&B name should be saved and displayed on the homepage.

**Status:** Open
# Bug 7: Logo Path Changes Are Not Reflected

**Module:** Admin → Branding

**Severity:** Medium

**Test Steps:**
1. Open Branding.
2. Change the existing logo path to a valid image path.
3. Click Submit.
4. Check the homepage logo.

**Actual Result:**
The updated logo is not displayed.

**Expected Result:**
The new valid logo should be saved and displayed correctly.

**Status:** Open
# Bug 8: Branding Submit Button Does Not Save Changes

**Module:** Admin → Branding

**Severity:** High

**Test Steps:**
1. Open Branding.
2. Modify any editable branding information.
3. Click Submit.
4. Refresh the page.

**Actual Result:**
The changes do not appear to be saved.

**Expected Result:**
The Submit button should save all valid changes and display a success notification.

**Status:** Open


# Bug 9: No Validation Error Messages

**Module:** Admin → Branding / General Forms

**Severity:** High

**Test Steps:**
1. Open a form in the admin panel.
2. Enter invalid information or leave required fields empty.
3. Click Submit.

**Actual Result:**
The application does not display any appropriate validation error messages.

**Expected Result:**
The application should display clear validation messages explaining what information is incorrect or missing.

**Status:** Open
# Bug 10: Admin Page Accessible After Logout Using Browser Back Button

**Module:** Admin → Authentication

**Severity:** Critical

**Test Steps:**
1. Log in to the admin panel.
2. Navigate to an admin page.
3. Click Logout.
4. Press the browser Back button.

**Actual Result:**
The browser displays the previous admin page after logout.

**Expected Result:**
Protected admin pages should not be accessible after logout. The application should redirect to the login page and validate authentication on every protected request.

**Additional Verification:**
Try accessing the admin URL directly after logout and check whether protected data or actions remain accessible.

**Status:** Open
# Bug 11: No Option to Change Temporary Admin Password

**Module:** Admin → Authentication

**Severity:** Critical

**Test Steps:**
1. Log in using the provided temporary admin credentials.
2. Check the available account or security settings.
3. Look for an option to change the temporary password.

**Actual Result:**
There is no clear option to change the temporary password to a personal password.

**Expected Result:**
The system should provide a secure password-change process and require administrators to replace temporary credentials.

**Status:** Open
# Bug 12: Admin Access Appears to Be Available Without Proper Authorization

**Module:** Admin → Authentication / Security

**Severity:** Critical

**Test Steps:**
1. Log out of the admin panel.
2. Open a private/incognito browser window.
3. Enter the admin dashboard URL directly.
4. Check whether the admin dashboard or protected data is accessible without logging in.

**Actual Result:**
Admin access appears to be possible without proper authorization.

**Expected Result:**
All admin pages and protected API requests must require valid authentication and authorization.

**Status:** Open
# Bug 13: Unexpected Admin Logout When Navigating Between Homepage and Admin

**Module:** Admin → Authentication / Session Management

**Severity:** High

**Test Steps:**
1. Log in to the admin panel.
2. Navigate to the public homepage using Front Page.
3. Try navigating back to the admin panel.
4. Observe the login session.

**Actual Result:**
Sometimes the admin session is unexpectedly logged out when navigating between the homepage and admin panel.

**Expected Result:**
The authenticated admin session should remain valid until the administrator explicitly logs out or the session expires.

**Status:** Open


# Feature Request: Improve Admin Dashboard UI/UX

**Module:** Admin Dashboard

**Description:**

The current admin interface would benefit from a modern, consistent and user-friendly design.

**Suggested Improvements:**

### 1. Messages
- Introduce a two-panel inbox layout.
- Add search and message filters.
- Show sender, subject, date and message preview.
- Add smooth transitions when opening messages.
- Improve unread message indicators.
- Add clear message details and deletion confirmation.

### 2. Rooms
- Improve room management table.
- Add room availability status.
- Use clear Edit and Delete actions.
- Improve room creation form layout.
- Display amenities using visual icons.

### 3. Booking Calendar
- Highlight the current date.
- Improve booking event colours.
- Add booking details when clicking an event.
- Add filters for rooms and booking status.

### 4. Dashboard
- Add summary cards for total rooms, available rooms, bookings and unread messages.
- Add a recent bookings section.
- Improve navigation and spacing.

### 5. General UI
- Use a consistent colour palette.
- Improve typography and button styling.
- Add success and error notifications.
- Improve mobile responsiveness.
- Add loading indicators and empty states.

**Expected Result:**

A modern, responsive and easy-to-use admin dashboard with consistent navigation and smooth interactions.

**Type:** Enhancement / UI Improvement
