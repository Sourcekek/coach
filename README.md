# Interview Copilot

Interview Copilot is a Mac app that listens to a video interview and shows short cues on your screen to help you answer. You're one of a few people trying it before anyone else, so please tell me what goes wrong (see the end). It isn't made by Anthropic: it uses your own Claude account through Anthropic's Claude Code.

This repository holds only the app's downloads, under Releases; its source code isn't here.

**Before you use it on a call.** Many interviews don't allow live AI help, and some places require everyone on a call to agree before it is transcribed. Use it only where that's allowed, or to practise. If you aren't sure, ask.

## What you need

- A Mac with Apple silicon (M1 or newer). It won't run on an Intel Mac.
- macOS 14.4 or later.
- A Claude Pro or Max plan. The answers come from your own Claude account.
- About 3 GB of free space, and a good internet connection for the first setup.
- Headphones are recommended for calls.

## Install it

1. Download **[Interview-Copilot.dmg](https://github.com/Sourcekek/interview-copilot-releases/releases/latest/download/Interview-Copilot.dmg)** (always the newest version), and open it.
2. Drag **Interview Copilot** onto the **Applications** folder in that window.
3. Open **Interview Copilot** from your Applications folder. The first time, macOS asks whether to open an app downloaded from the internet: choose **Open**.

The app has no Dock icon. It lives in the menu bar at the top right of the screen; click its name to see its menu.

## The setup window

It opens by itself the first time. Go through its steps in order:

1. **Speech model.** Choose **Download speech model** (2.3 GB, a few minutes). It stays on your Mac; speech is turned into text on your Mac.
2. **Microphone and call sound.** macOS asks twice: once for the microphone, once for recording the sound your Mac plays. Choose **Allow** both times. (If you said no by mistake, the step has buttons that open the right place in System Settings.)
3. **Answers.** Choose **Install Claude Code**, wait a minute, then choose **Sign in to Claude**. Your browser opens Anthropic's sign-in page: sign in with your Claude account, then come back. If the page shows a code instead, paste it into the box in the setup window. No Terminal is needed.
4. **Your first profile.** Choose **Make one from your documents**, pick your résumé and the job posting, read the draft, fix anything wrong, and save it. This is what the copilot knows about you.
5. **Practice interview.** It plays a short recorded question through your speakers. Watch for a cue to appear.

Then choose **Finish setup**.

## In an interview

- Join the call as usual. Cues appear in the overlay as the interviewer asks questions.
- **⌃⌥P** (Control-Option-P) pauses and resumes listening. The menu has the same item.
- The full guide is in the menu: **Guide**.

## When something goes wrong

- **No cues:** choose **Sound Check** in the menu.
- **It seems stuck:** choose **Restart Backend** in the menu. Your settings and profiles stay.
- **Telling me about it:** choose **Copy Diagnostics** in the menu and paste it into a message to me, with a sentence about what happened. Diagnostics never include what was said on a call.

## Updates and removing it

- The app tells you when there's a newer version, and its menu has **Check for Updates…**. To update, quit the app from its menu, download the new Interview-Copilot.dmg, drag the app onto **Applications** and choose **Replace**. Your settings and profiles stay.
- To remove it, quit it from its menu and drag it to the Trash. Its settings, profiles and call records stay in your Library folder (Application Support, then Interview Copilot) until you delete that folder too.

## Privacy

Interview Copilot sends no analytics. Speech is turned into text on your Mac, and no audio leaves it or is kept. To write each answer, the recent conversation and your profile are sent to Claude at Anthropic, through your own Claude account. A written record of each call stays on your Mac, for 30 days unless you change that in Settings, under Privacy. The update check asks the download site for one small file and sends nothing else.
