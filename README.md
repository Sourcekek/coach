# Coach

Coach is a Mac app that listens to a video call, such as an interview or a work meeting, and shows short cues on your screen to help you answer. You're one of a few people trying it before anyone else, so please tell me what goes wrong (see the end). It isn't made by Anthropic: it uses your own Claude account through Anthropic's Claude Code.

This repository holds only the app's downloads, under Releases; its source code isn't here. The download page is [sourcekek.github.io/coach](https://sourcekek.github.io/coach/).

<!-- README only (not in docs/TESTER_GUIDE.md): keep this button when the guide below is refreshed. Same Ko-fi page as the download page's button. -->
<a href="https://ko-fi.com/charlesswilliams"><img src="coffee-button.svg" alt="Buy me a coffee" width="260" height="80"></a>

**Before you use it on a call.** Many interviews don't allow live AI help, and some places require everyone on a call to agree before it is transcribed. Use it only where that's allowed, or to practise. If you aren't sure, ask.

## What you need

- A Mac with Apple silicon (M1 or newer). It won't run on an Intel Mac.
- macOS 14.4 or later.
- A Claude Pro or Max plan. The answers come from your own Claude account.
- About 3 GB of free space, and a good internet connection for the first setup.
- Headphones are recommended for calls.

## Install it

1. Download **[Coach.dmg](https://github.com/Sourcekek/coach/releases/latest/download/Coach.dmg)** (always the newest version), and open it.
2. Drag **Coach** onto the **Applications** folder in that window.
3. Open **Coach** from your Applications folder. The first time, macOS asks whether to open an app downloaded from the internet: choose **Open**.

The app has no Dock icon. It lives in the menu bar at the top right of the screen; click its name to see its menu.

## The setup window

It opens by itself the first time. Go through its steps in order:

1. **Speech model.** Choose **Download speech model** (2.3 GB, a few minutes). It stays on your Mac; speech is turned into text on your Mac.
2. **Microphone and call sound.** macOS asks twice: once for the microphone, once for recording the sound your Mac plays. Choose **Allow** both times. (If you said no by mistake, the step has buttons that open the right place in System Settings.)
3. **Answers.** Choose **Install Claude Code**, wait a minute, then choose **Sign in to Claude**. Your browser opens Anthropic's sign-in page: sign in with your Claude account, then come back. If the page shows a code instead, paste it into the box in the setup window. No Terminal is needed.
4. **Your first profile.** Choose **Make one from your documents**, pick your résumé and the job posting, read the draft, fix anything wrong, and save it. This is what the copilot knows about you. (For a meeting, choose **a meeting** at the top and add the agenda and your notes instead.)
5. **Practice interview.** It plays a short recorded question through your speakers. Watch for a cue to appear.

Then choose **Finish setup**.

## Your prep: what makes the cues good

Coach answers from your profile: a short prep document for one call. The cues can only be as good as the prep.

- **Keep it short.** One or two pages. The whole prep goes with every cue, so a long one makes cues slower.
- **Exact facts.** Your experience, numbers with units, names and dates, written the way you'd say them.
- **Likely questions,** each with your best one- or two-sentence answer.
- **Things not to say:** anything you mustn't claim or share. Coach follows these.
- **How you want to sound,** for example "answer first, then one example, under a minute".
- **One profile per call.** Pick the right one under **Profile** in the menu before the call starts.

**Let your own AI write it.** Paste this into ChatGPT or Claude along with your documents (résumé, job posting, notes, agenda):

```
Write a prep file for Coach, an app that shows me short cues during a live call.
Use only facts from the documents I attach; never invent experience, numbers,
names or results. If something useful is missing, write "<topic> isn't covered
here; don't claim it." Keep it under 800 words, in Markdown, with these sections:
the call (who, what it's for, when); about me; key facts and figures, with units;
likely questions with my best one- or two-sentence answers; things not to say;
how I want to sound; questions I want to ask. If this is a meeting rather than
an interview, make the first line "# MEETING: <title>".
```

Read what it writes and fix anything wrong. Then, in Coach, open **Settings…**, then **Profiles**. Choose **New profile**, then **Edit**, replace the template with the text, and save (⌘S). Coach can also write the draft itself, for an interview or a meeting: **Start from your documents…** on the same tab.

## Meetings

Coach can also help in a work meeting, such as a project review or a client call, where you need the details at hand. In a meeting it gives a cue when someone asks you something, and also when a topic, figure or date from your notes comes up. It also points out anything said that conflicts with your notes.

1. In **Settings…**, under **Profiles**, choose **Meeting** next to **New profile**. Type a name, then choose **Create profile**.
2. Choose **Edit** and fill in the meeting template: the purpose, the people, key facts and figures, likely questions, and what not to say. Or paste what your AI wrote, keeping its first line, `# MEETING: …`.
3. Before the meeting, choose **Use** on it. Coach sees the `# MEETING` line and answers as in a meeting. The overlay calls the other side **Others**.

**Or let Coach draft it.** Under **Profiles**, choose **Start from your documents…**, then **a meeting**. Add the agenda, notes or reports, and fill in what you know about the meeting. Read the draft and its **Could not confirm** list, fix anything wrong, then choose **Save and use it now**. Where two documents disagree, the draft keeps both versions and lists the conflict for you to check.

Meeting support is newer than the interview side, so please tell me how it does.

## In an interview

- Join the call as usual. Cues appear in the overlay as the interviewer asks questions.
- **⌃⌥P** (Control-Option-P) pauses and resumes listening. The menu has the same item.
- The full guide is in the menu: **Guide**.

## When something goes wrong

- **No cues:** choose **Sound Check** in the menu.
- **It seems stuck:** choose **Restart Backend** in the menu. Your settings and profiles stay.
- **Telling me about it:** choose **Copy Diagnostics** in the menu and paste it into a message to me, with a sentence about what happened. Diagnostics never include what was said on a call.

## Updates and removing it

- The app tells you when there's a newer version, and its menu has **Check for Updates…**. To update, quit the app from its menu, download the new Coach.dmg, drag the app onto **Applications** and choose **Replace**. Your settings and profiles stay.
- To remove it, quit it from its menu and drag it to the Trash. Its settings, profiles and call records stay in your Library folder (Application Support, then Coach) until you delete that folder too.

## Supporting it

Coach is free. If it helps you, you can chip in at [ko-fi.com/charlesswilliams](https://ko-fi.com/charlesswilliams).

## Privacy

Coach sends no analytics. Speech is turned into text on your Mac, and no audio leaves it or is kept. To write each answer, the recent conversation and your profile are sent to Claude at Anthropic, through your own Claude account. A written record of each call stays on your Mac, for 30 days unless you change that in Settings, under Privacy. The update check asks the download site for one small file and sends nothing else.
