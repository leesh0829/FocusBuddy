<p align="center">
  <img src="assets/branding/app-icon-v1/icon-256.png" alt="FocusBuddy icon" width="128" height="128" />
</p>

# FocusBuddy

> A friendly focus companion that shows where your day actually goes.

**FocusBuddy** is a Windows desktop app that automatically tracks which apps you actively use,
then helps you reduce distractions when it’s time to focus.

It is designed less like a developer analytics tool and more like a
**personal productivity partner you can use every day**.

---

## Why FocusBuddy?

Use FocusBuddy if you want to:

- catch the “just 5 minutes” pattern that turns into an hour on distracting apps
- understand where your time went at the end of the day
- stay on track during study or deep work sessions
- improve productivity with real data, not just guesswork

---

## Core Features

### 1) Automatic activity tracking
No start/stop timer needed. FocusBuddy tracks your active foreground window automatically.

### 2) Category-based insights
Your app usage is grouped into categories so you can quickly spot patterns like:
- Work vs. Entertainment
- Productive vs. Distracting time

### 3) Clear daily dashboard
- Total usage time today
- Usage breakdown by category
- Last 7 days trend
- Top 5 most-used apps today

### 4) Focus Mode
When distracting apps are opened during focus time, FocusBuddy can:
- show a reminder popup
- optionally auto-minimize selected distracting apps

### 5) System tray quick controls
Run quietly in the background and control it from the tray:
- Open Dashboard
- Toggle Focus Mode
- Exit App

---

## Who is it for?

FocusBuddy is a great fit for:

- students building consistent study routines
- remote workers who want better attention control
- anyone who feels “busy all day” but struggles to see real progress
- users who want lightweight, automatic time-awareness without complexity

---

## Where is data stored?

FocusBuddy stores data locally on your machine.

- Database: `%AppData%/FocusBuddy/focusbuddy.db`
- Settings: `%AppData%/FocusBuddy/settings.json`
- Logs: `%AppData%/FocusBuddy/focusbuddy.log`

---

## Reset Setup (if install/build keeps failing)

If you deleted generated files or your local install is in a broken state, run:

```powershell
pwsh ./scripts/reset-setup.ps1
```

Optional: also wipe local app data (`%AppData%/FocusBuddy`) and rebuild cleanly:

```powershell
pwsh ./scripts/reset-setup.ps1 -CleanUserData
```

This script will:
- remove `bin/` and `obj/` folders
- clear NuGet caches
- run `dotnet restore` and `dotnet build -c Release`

---

## Quick Start

```bash
dotnet restore
dotnet build -c Release
dotnet run
```

---

## Tech Stack (brief)

- .NET 8 WPF
- MVVM (CommunityToolkit.Mvvm)
- SQLite (Microsoft.Data.Sqlite)
- Serilog

> More detailed developer architecture and deployment docs can be split into `docs/` later.


## Windows 설치 마법사

[Releases](https://github.com/leesh0829/FocusBuddy/releases)에서 **FocusBuddy-1.0.2-Setup.exe**를 내려받아 실행하세요. 설치 경로를 선택하면 시작 메뉴·바탕화면 바로가기와 Windows 앱 제거 항목이 등록됩니다. 기본 경로는 `%LOCALAPPDATA%\Programs\FocusBuddy`입니다.

기존 앱은 정상 종료한 뒤 같은 설치 경로에 업데이트하세요. 재설치·제거는 설정과 사용자 데이터를 지우지 않습니다. 함께 있는 `FocusBuddy.exe`와 `update-windows.json`은 기존 자동 업데이트 호환용이며, 처음 설치할 때는 **Setup.exe**를 선택하세요.
