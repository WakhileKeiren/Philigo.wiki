# Features

## For Children

**Four playable games.** Each game is fully functional, not a mockup.

- **Pill Runner** — an endless runner where the character collects pills and dodges obstacles. Tap left or right to change lanes. Speed increases over time. High scores are saved.

- **Pill Match** — a match-3 puzzle. Swap adjacent tiles to line up three or more identical icons. Matched tiles pop, new tiles fall, and chains resolve automatically. A hint system is available for 5 coins.

- **Memory Cards** — flip cards to find matching pairs of medical icons. Tracks moves, time, and score. A time bonus rewards fast completion.

- **TB Quiz** — ten questions about TB treatment, adherence, side effects, and nutrition. Each answer comes with an explanation. Correct answers earn coins.

**Daily pill tracker.** Three pill slots per day (morning, afternoon, evening). Tap a slot when the dose is taken. Each tap earns coins, builds a streak, and triggers a celebration when all three are completed.

**Coins and rewards.** Coins are earned from taking pills and playing games. They accumulate and can be used for hints or simply collected as a score.

**Twelve achievements.** Badges unlock for milestones: first pill taken, seven-day streak, 50 coins collected, quiz master, and more. Each unlock triggers a modal and a notification sound.

**Progress ring.** A visual ring on the home screen shows the percentage of the 180-day treatment journey completed.

**Treatment day counter.** Shows which day of treatment the child is on, out of 180.

**Sound effects and haptics.** Simple tones generated via the Web Audio API — no audio files needed. Vibration feedback on supported devices.

**Dark mode.** Toggle between light and dark themes.

## For Caregivers and Healthcare Workers

**PIN-protected access.** The caregiver dashboard requires a four-digit PIN set during onboarding. Children cannot access clinical data.

**Adherence dashboard.** A weekly grid shows which days had all doses taken, which were missed, and which is today. Colour coding makes patterns immediately visible.

**Statistics panel.** Displays adherence rate, total pills taken, current streak, missed doses, and treatment day.

**Alerts.** Automatic notifications for missed doses, milestone streaks, and upcoming appointments.

**Education hub.** Three sections: about TB treatment, common side effects, and when to seek urgent care. Content is written for caregivers, not children.

**Side-effect guide.** Lists common side effects (nausea, appetite loss, orange urine) and clearly separates them from urgent warning signs (difficulty breathing, jaundice, severe rash).

**Appointment tracking.** Upcoming clinic visits with dates, times, locations, and provider names. Badges indicate urgency.

**Supporting your child section.** Practical guidance on encouraging adherence without punishment.

## Technical Features

**Progressive Web App.** Installable on Android home screens. Launches standalone without a browser UI.

**Offline support.** A service worker caches all HTML, CSS, JavaScript, and manifest files. The app works with no internet connection after first load.

**No backend.** No server, no database, no API keys. Everything runs client-side.

**Device-local storage.** Game state, adherence data, and achievements are stored in the browser's local storage. Data persists between sessions but never leaves the device.

**Zero dependencies.** No npm packages, no CDN libraries (other than Google Fonts). The entire app is plain HTML, CSS, and JavaScript.

**Mobile-first layout.** Designed for a 480px-wide viewport but responsive up to tablet size.

**Sound via Web Audio API.** All sound effects are generated programmatically — no MP3 or WAV files.

**Haptic feedback.** Vibration patterns on supported devices for taps, wins, and errors.

**Accessible colour contrast.** Text and UI elements meet WCAG AA contrast ratios in both light and dark modes.

**Reduced motion support.** Animations respect the user's `prefers-reduced-motion` setting where applicable.