# 📞 CapJoan 911 CallTaker

### A guided call-taking companion for GTA 5 RP

![Version](https://img.shields.io/badge/version-0.0.24_Alpha-blue)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![Status](https://img.shields.io/badge/status-Alpha-orange)

**Ask the right questions. Record the details. Copy your report into CAD.**

CapJoan 911 CallTaker helps roleplay dispatchers handle Police, Fire and EMS calls through guided questions and a live call report.

> **Designed to work alongside your CAD system.**
> The app does not dispatch units or submit reports automatically.

---

## ✨ Features

### Guided call-taking
- Police, Fire and EMS call types.
- Searchable call types with identifying numbers for easier bug reporting.
- Relevant follow-up questions based on the caller’s answers.
- EMS wording tailored to callers reporting their own condition or someone else’s.
- Answer buttons that automatically advance to the next applicable question.
- Optional steps can be skipped.

### Live CAD reports
- Copy the full report **at any time**.
- Copy all descriptions or an individual report entry.
- Edit recorded answers through their report cards.
- Uppercase descriptions separated by ` // `.
- Short report labels, including `PT AGE:` and `28:` for plates.
- Type a standalone `77` to insert a description separator.
- Add **STAGE** at the beginning of supported call descriptions.

### Quick call entry
**BASIC CALL** brings incident details, vehicle descriptions, person descriptions and caller information together on one page.

Escalate to a specific call type and carry your recorded information over.

### Location search
- Searchable postals from **001 to 946**.
- Searchable street names.
- Custom addresses, intersections and landmarks.
- Optional location and caller-details questions.

### TeamSpeak integration
- Visual and audio alerts for configured 911, 311 and Priority channels.
- Channel-switch buttons.
- Editable channel IDs and group names.
- Options to show or hide channel groups.
- Automatic connection and retry after setup.
- Three configurable channel shortcuts without monitoring or alerts.

### Desktop controls
- Always-on-top option.
- Clickable mute control that turns **red when muted**.
- Continue and copy-description chimes.
- Optional Continue keybinding.
- Saved preferences.
- Optional Discord Rich Presence.

---

## 📥 Installation

1. Download the complete CallTaker ZIP.
2. Right-click it and select **Extract All**.
3. Open the extracted folder.
4. Launch **CapJoan-911-CallTaker.exe**.

**Keep all included files and the `sounds` folder together.**

Do not move the EXE on its own or launch it directly from inside the ZIP.

### Requirements

- Windows with .NET Framework 4.x.
- TeamSpeak 3 with ClientQuery enabled for TeamSpeak features.
- Discord desktop for optional Rich Presence.

---

## 🚀 Taking a call

1. Enter the location, or leave it blank to skip it.
2. Search for a call type or choose **BASIC CALL**.
3. Ask the question displayed and record the caller’s answer.
4. Click **Continue**, or select an answer button.
5. Copy the information you need and paste it into your CAD.

**You can skip optional steps and copy your progress at any time.**

A skipped answer is not automatically recorded as **No**.

---

## 📋 Copying your report

| Control | What it copies |
| --- | --- |
| Copy report so far | The full report |
| Copy all descriptions | All description entries |
| Copy on a report card | That individual entry |
| Ctrl + Shift + C | The full report |

Reports contain the location, call type, description and caller information without field headings.

Description entries use **UPPERCASE** and are separated by ` // `.

---

## ⚙️ Settings

Use **Settings** to configure:

- Location and caller-details questions.
- Continue keybinding.
- TeamSpeak connection and channel IDs.
- Channel names and visibility.
- Three channel shortcuts.
- Discord Rich Presence.

Your preferences are saved for the next launch.

Use the **pin icon** to keep CallTaker above other windows.

Use the **speaker icon** to mute app audio. Visual alerts remain active while muted.

---

## 🎧 TeamSpeak setup

1. Open TeamSpeak 3.
2. Enable its **ClientQuery** plugin.
3. Enter your own ClientQuery API key in CallTaker Settings.
4. Check the channel IDs for your server.
5. Keep monitored channels subscribed in TeamSpeak.

The usual local ClientQuery port is **25639**.

| Channel | Default ID |
| --- | ---: |
| Los Santos — 911 | 13625 |
| Los Santos — 311 | 13624 |
| Blaine County — 911 | 3195 |
| Blaine County — 311 | 3196 |
| Priority 911 | 3197 |

Channel IDs may differ between servers and can be changed in Settings.

---

## 🔒 Privacy and saving

- Each user configures their own TeamSpeak connection.
- Preferences are stored in the user’s Windows profile.
- The saved TeamSpeak key is protected for that Windows account.
- The distributed package contains no personal settings or saved TeamSpeak key.
- Caller names, locations and report contents are not published through Discord Rich Presence.

> **The active call is not saved as a call history.**
> Copy important information before closing the app.

---

## 🐛 Bugs and suggestions

Use **Bug / suggestion** in the app to prepare a report containing the version, call number and current question ID.

Include:
- What you were doing.
- What you expected to happen.
- What actually happened.
- A screenshot, if helpful.

Review your report and post it to the support Discord yourself. Reports are not submitted automatically.

## 💬 Support

**[Join the CapJoan Designs Discord](https://discord.gg/PST6JBy)**

---

### ⚠️ Roleplay use

CapJoan 911 CallTaker is an Alpha roleplay application. It is not a certified emergency medical dispatch system. Follow your community’s dispatch procedures.

---

**© 2026 CapJoan Designs. All rights reserved.**
