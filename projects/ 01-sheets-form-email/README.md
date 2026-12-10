# 01 · Form → Google Sheets → routed email alerts
! [Workflow] (workflow.png)

A lead form that saves every submission to Google Sheets, then sends a different email depending on the person's occupation.

**Flow:** Form Trigger (name, email, occupation) → Google Sheets *append or update* → Filter (skip students) → Switch (Engineer / Doctor) → Gmail alert per branch → Merge → summary email.

**Skills:** n8n Form Trigger, Google Sheets & Gmail via OAuth, Filter / Switch / Merge routing.

**Setup:** connect Google Sheets + Gmail credentials, replace `YOUR_GOOGLE_SHEET_ID` and `you@example.com`.
