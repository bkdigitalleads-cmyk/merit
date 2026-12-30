# Merit change log

Newest first. One entry per commit: date, version/build, what changed and why.

- 2026-12-28: Version 1.0.4 build 8 (from 1.0.3 build 7; branch claude/keyboard-notes-and-settings, pull request, NOT merged). The keyboard no longer covers what you type.
  - What changed: src/screens/EntryForm.tsx (the form's ScrollView takes `automaticallyAdjustKeyboardInsets`, the KeyboardAvoidingView is off on iOS so the two do not both move the page, and the Notes box gets `scrollEnabled={false}` so the page scrolls, not the box) and src/screens/Settings.tsx (the same inset on the Settings ScrollView, for the supervisor and target hours boxes). app.json: version 1.0.4, ios.buildNumber 8.
  - Why: in the simulator sweep of Dec 27 the Notes box on an entry and "Usual supervisor or coordinator" in Settings sat behind the keyboard. The patch is the one tested there (pictures: merit-notes-behind-keyboard-before.png, merit-notes-after-fix.png, merit-settings-behind-keyboard-before.png, merit-settings-after-fix.png), applied unchanged.
  - This build is to be made on Brian's Mac, not in Expo's cloud. When the pull request is merged after that, the merge commit message must carry `[eas skip]`, or the EAS workflow builds number 8 a second time and the upload fails. The store listings for 1.0.4 (ten where there were three) are entered in App Store Connect, not here.
  - Noticed, not changed (same sweep): AUDIT.md number 1 is still open and was seen again (Target hours 25, cleared and typed as 40, becomes 140, and the PDF prints it); the PDF has no top margin from page 2 on and does not repeat the column names.
  - Checked: npx tsc --noEmit passes with no errors. The repo has no unit tests. No purchases code or database code touched.
- 2026-11-03: Website only, no app build (app.json still 1.0.3 build 7). Support address on the website changed from the personal Gmail to bkdigitalleads@gmail.com in index.html, privacy.html, support.html. App source, app.json and store/ untouched; the in-app support address changes in the next release.
  - Checked: .eas/workflows/deploy.yml only runs on pushes to main that touch app.json, eas.json, package*.json, App.tsx, index.ts, src/ or assets/, so this commit (website files and NOTES.md only) starts no EAS build or submit. git grep shows no brianwkershner left in the changed files. support.html: the em dash on the changed line is now a period, to match the other sites.
- 2026-10-15: Added CLAUDE.md, AUDIT.md (read-only bug check from Cowork) and this log. No app code changed. Live version 1.0.3 build 7.
