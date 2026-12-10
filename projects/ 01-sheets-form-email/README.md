# 01 · Form → Google Sheets → routed email alerts

A mini sign-up system: a form saves every answer to Google Sheets, then sends a personalised email based on the person's job.

![Workflow](workflow.png)

## How it works
1. **Form Trigger**: a web form asks for first name, last name, email and occupation (Student, Engineer, Doctor).
2. **Google Sheets (append or update)**: each answer is saved as a row. If the same email signs up again, the row is updated instead of duplicated.
3. **Filter**: students are skipped and get no email.
4. **Switch**: works like "if / else if". Engineers and Doctors go down different paths.
5. **Gmail**: each path sends its own email, so each job gets a different message.
6. **Merge**: the paths join again and one summary email is sent.

## What I learned
- The four basics of any automation: collect (form), store (Sheets), decide (Filter / Switch), act (Gmail)
- Connecting Google Sheets and Gmail to n8n with OAuth
- Debugging: the Filter compared `student` with `Student` case-sensitively, so students weren't skipped. I fixed it.

## Tools used
n8n · Google Sheets · Gmail

## Try it
Import `form-to-sheets-email.json` into n8n, connect your own Google Sheets and Gmail credentials, and replace `YOUR_GOOGLE_SHEET_ID` and `you@example.com` with your own.
