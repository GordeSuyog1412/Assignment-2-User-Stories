# Set B - Acceptance Criteria

## US-1: Student Registration
- Given the student is on the registration page.
- When the student submits valid registration details.
- Then the system creates a student account and displays confirmation.

## US-2: Student Login
- Given the student has a registered account.
- When the student enters correct login credentials.
- Then the system displays the student dashboard.

## US-3: View Events
- Given upcoming events exist.
- When the student opens the events page.
- Then the system displays upcoming events with titles and dates.

## US-4: Event Registration
- Given the student is logged in and the event has available places.
- When the student selects Register.
- Then the system records the participation request as Pending.

## US-5: Add Event
- Given the admin is logged in.
- When the admin submits valid event details.
- Then the system saves the new event.

## US-6: Approve Participation
- Given a pending participation request exists.
- When the admin approves the request.
- Then the system changes its status to Approved.

## US-7: View Reports
- Given the faculty coordinator is logged in and participation records exist.
- When the coordinator selects an event report.
- Then the system displays participation counts by status.
