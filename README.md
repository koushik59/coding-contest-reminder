# 🚀 Coding Contest Reminder

An automated coding contest tracking and reminder system built using **n8n, JavaScript, LeetCode GraphQL API, CodeChef API, and Google Calendar API**.

The project automatically tracks upcoming coding contests and adds them to Google Calendar so that you don't miss important competitions.

## ✨ Features

- **Automated Contest Tracking:** Fetches upcoming contests from LeetCode and CodeChef.
- **6-Hour Synchronization:** Automatically checks for new contests every 6 hours.
- **Google Calendar Integration:** Creates calendar events for upcoming contests.
- **5-Minute Reminder:** Sends a Google Calendar popup notification 5 minutes before each contest.
- **Daily Contest Summary:** Checks for contests happening that day and creates a summary event at 9:10 AM IST.
- **Duplicate Prevention:** Checks existing calendar events before creating new ones.
- **Timezone Support:** Uses Asia/Kolkata for contest date and time processing.

## 🛠️ Tech Stack

- n8n – Workflow Automation
- JavaScript – Data Processing
- LeetCode GraphQL API
- CodeChef API
- Google Calendar API
- OAuth 2.0 – Authentication

## ⚙️ Workflow Architecture

1. Schedule Trigger starts the contest synchronization.
2. LeetCode and CodeChef APIs fetch upcoming contests.
3. JavaScript processes contest names, URLs, start times, and end times.
4. Merge combines contest data from both platforms.
5. Google Calendar is checked for existing events.
6. New contests are added to Google Calendar with reminders.

A separate daily workflow checks whether contests are happening that day and creates a summary calendar event.

## 📂 Repository Structure

```text
coding-contest-reminder/
│
├── contest_reminder_workflow_public_github.json
└── README.md
```

## 🚀 Setup Instructions

1. Install or access an n8n instance.
2. Import the workflow JSON file.
3. Connect your own Google Calendar account using OAuth 2.0.
4. Select your Google Calendar in the Google Calendar nodes.
5. Set the workflow timezone to `Asia/Kolkata`.
6. Verify the schedule triggers and reminder settings.
7. Activate the workflow.

**Note:** The imported workflow requires your own Google Calendar credentials. Do not share OAuth secrets or access tokens.

## 🔔 Reminder Configuration

| Feature | Configuration |
|---|---|
| Contest synchronization | Every 6 hours |
| Daily summary | 9:00 AM trigger |
| Summary calendar event | 9:10 AM |
| Contest notification | 5 minutes before |
| Timezone | Asia/Kolkata |

## 🎯 Project Goal

To simplify coding contest tracking by automating contest discovery, calendar scheduling, and timely notifications.

## 👨‍💻 Author

**Koushik Rapolu**

GitHub: [@koushik59](https://github.com/koushik59)
