How Copilot assisted

Activity 1: foundation. Copilot helped outline the Event Card (name, date, location), suggested @bind-Value for two-way binding, and helped define routes for the event list, details and registration pages.

Activity 2: debugging and optimisation. Copilot helped identify missing input validation, unhandled invalid paths and slow rendering of large lists. The fixes were data annotations with a past-date check, route constraints with "not found" views, and Virtualize with @key.

Activity 3: advanced features. Copilot helped build the validated registration form, session state kept in sessionStorage, and the attendance tracker. It also guided a review for best practices and unused packages.

Test checklist
Save a card with an empty name or a past date: errors appear.
Visit /abc and /events/999: a "not found" message appears.
Add 5,000 test events and scroll. In browser developer tools, only the visible cards should be in the page.
Submit a blank or invalid email, then register twice with the same email.
Refresh after registering: the session remains. Mark attendance.
Limits

Event edits are lost on refresh. Registrations and attendance stay in one browser tab; a real deployment needs a server, database and sign-in.
