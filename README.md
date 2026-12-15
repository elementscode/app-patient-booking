![Patient Booking: One day at the front desk, with each doctor's visits, the visit type and whether the intake form is in.](.github/patient-booking.png)

# Patient Booking

An open source patient booking app for an eye care practice, with online booking, visit emails, a front desk day view and patient records. Use the patient booking app as it is, or ask an AI agent such as Claude Code for each change your practice needs.

**[Run the patient booking app on your machine](https://elements.dev/apps/patient-booking)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Online booking.** A patient picks a visit type, a doctor or the first available, then a day and a time. No account is needed.
- **Visit page.** Each booking has its own link. The patient reschedules or cancels a visit that has not started from the visit page.
- **Intake form.** The patient fills in insurance, current eyewear, symptoms and medications before the visit. The front desk sees whether the intake is in.
- **Front desk day view.** Staff see each doctor's visits for a day and check patients in or mark visits complete. A booking made by a patient appears on the open day view.
- **Patient records.** Staff search patients by name, email or phone and open a record with contact details, upcoming visits and past visits.
- **Reminder and recall emails.** A patient gets a confirmation after booking and a reminder within a day of the visit. A patient due for a yearly exam gets a recall email.

## Elements

You continue building the patient booking app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This patient booking app is built with these parts of Elements:

- **Sign-in and sessions.** Front desk staff sign in with an email and password to open the day view and patient records.
- **Channels.** A booking, a cancellation, a check-in or an intake form tells every open day view to refresh.
- **Jobs and cron.** A job runs every 15 minutes to send visit reminders, and a job runs each morning at 7am to send recall notices.
- **Email.** The confirmation, reminder and recall emails sent to patients.
- **RPC functions.** The browser calls server functions directly to book, reschedule, cancel, check in and search patients.
- **Migrations.** SQL files define the tables and the sample doctors, staff, patients and visits, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
