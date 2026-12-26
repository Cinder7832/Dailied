# Dailied

Dailied is a free shared daily challenge app. Everyone gets the same three real-life tasks each Europe/London day: complete them, build a streak, earn points, help defeat the weekly boss, and compare ranks with the group.

**Open Dailied on web:** <https://cinder7832.github.io/Dailied/>

This repository contains the generated static site deployed to GitHub Pages. Application source, Supabase migrations, and Edge Functions live in the separate `Cinder7832/Dailied-Code` repository.

## Highlights

### Three shared tasks every day

- Everyone receives the same three randomly selected active tasks.
- Each completion earns the points shown on the task.
- Prior streak days add 1% each, up to a 25% streak bonus.
- Tap a completed task again before the UK day ends to undo it and reverse its effects.
- Add an optional note of up to 100 characters when completing a task.

### Photo evidence and participants

- Complete with or without a photo.
- Use the camera, choose an image, or drag and drop on supported web browsers.
- The first evidence image for a completion earns a 10-point bonus.
- Share evidence with everyone or accepted friends only.
- Change visibility or remove your image later.
- See who completed a task, their note, their evidence, and a full point breakdown.

Evidence images are temporary and are cleared after their UK day; completion history and earned points remain.

### Streaks, saves, and Craig

- Complete at least one task each day to maintain your streak.
- Earn a streak save after every seven real completion days in an unbroken streak.
- Use saves to protect missed days and preserve your visible streak and multiplier.
- Every task-earned point also deals one damage to Craig, the shared 1,000 HP weekly boss.
- Streak and evidence bonuses count as damage; gifts do not.
- Undoing a task restores Craig's HP and can revive him.

### History and ranks

- Browse scheduled completed and missed tasks by day.
- Search, sort newest/oldest, and filter completed or missed entries.
- See protected missed days, completion notes, participant evidence, and point breakdowns.
- Compare daily, weekly, and all-time task-earned score.
- Gifts never change earned score or leaderboard position.

### Friends, gifts, and comments

- Search players and send friend requests.
- Friend relationships and profiles are shared with Breeze Client.
- Use a combined inbox for incoming friend and gift requests.
- Gift settled points or streak saves; accept, reject, or cancel pending requests.
- Pending gifts reserve the sender's balance and expire after seven UK days.
- Comment on each task, reply one level deep, vote, and edit or delete your own comments.

### Account and personalization

- Sign in with email/password or Google through Supabase Auth.
- Use the same account and shared profile as Breeze Client.
- Edit your display name, profile picture (including animated GIFs, up to 5 MB), bio, and bio alignment.
- Recover, create, or change a password.
- Search GIPHY and KLIPY for a GIF profile picture.
- Permanently delete your account from Settings > Account.
- Choose system, light, or dark appearance.
- Enable optional opening notes and reopen the app guide at any time.

### Notifications and updates

- Choose morning, midday, or evening daily reminders.
- Control alerts for Craig, gift requests, friend requests, and Android updates.
- Supported browsers can receive closed-site push notifications after permission is granted.
- Installed Android builds can check GitHub Releases for signed APK updates and changelogs.

### Discord Activity

Dailied can run inside Discord and supports:

- `/dailied play`
- `/dailied today`
- `/dailied leaderboard`

Daily Discord posts are synchronized from the same Supabase task and scoring state used by the app.

## Install the PWA

- **iPhone/iPad:** open the site in Safari, tap Share, then **Add to Home Screen**.
- **Android:** use the browser's **Install app** or **Add to Home screen** action.
- **Desktop:** use the install button offered by a compatible browser.

Dailied needs a network connection for sign-in and current app data. Its service worker handles push notifications; it is not an offline data cache.

## Deployment repository

The root files in this repository are produced by the Expo web build in `Dailied-Code`. The Pages workflow at `.github/workflows/pages.yml` uploads this repository root whenever `main` is pushed or the workflow is run manually.

Do not edit generated `_expo/` JavaScript bundles directly. Product changes belong in the source repository and should be rebuilt, tested, then synchronized here.

## License

Copyright 2026 Devanand Asai. All rights reserved.
