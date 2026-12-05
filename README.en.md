# MacDuck

[Русский](README.md) · **English**

<img src="MacDuck/Utilities/Assets.xcassets/AppIcon.appiconset/image%20233.png" alt="MacDuck icon" width="96" height="96" align="right">

A macOS utility that combines a quick launcher, clipboard history, a task list, and a Pomodoro timer in one window. Built as a coursework project.

## Features

| Section | What it does |
|---|---|
| Quick launcher | Search for and launch apps, files, and commands. Open the launcher with a global keyboard shortcut. |
| Clipboard | Browse copied items, keep useful entries, and paste them with keyboard shortcuts. |
| Tasks | Create, edit, and mark tasks as complete. |
| Pomodoro | Time work sessions and breaks, use a floating window, and view statistics. |

## Run

Open [MacDuck.xcodeproj](MacDuck.xcodeproj), choose the **MacDuck** scheme, and select **My Mac** as the destination. The deployment target is macOS 15 or later. For actions that control other apps, MacDuck asks for permission in the macOS Accessibility settings.

The [interface](MacDuck/Scenes) uses SwiftUI. The [system services](MacDuck/Services) use AppKit and Carbon to work with windows, the clipboard, and global keyboard shortcuts.
