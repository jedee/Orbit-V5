# Orbit — Daily Rings for Nigeria

A PWA life tracker with daily activity rings, streak tracking, achievements, and friends.

## Deploy to GitHub Pages

```bash
# Clone your repo
git clone https://github.com/jedee/orbit
cd orbit

# Copy all files from this zip into root
cp -r orbit-v5/* .

# Commit and push
git add .
git commit -m "Orbit v2 - daily rings, calendar, friends, achievements"
git push origin main
```

Then go to: **Settings → Pages → Source: main branch / root**

Your app will be live at: `https://jedee.github.io/orbit`

## Friend Sync (Real-time)
Friends currently use demo data. For live sync:
1. Create a free [Firebase](https://firebase.google.com) project
2. Enable Firestore + Auth (anonymous)
3. Replace `MOCK_FRIENDS` and `addFriendSheet` logic with Firestore reads/writes
4. Friends only ever see: rings progress, streak, level — never spending/income

## Features
- **Daily rings** — reset at midnight, reflect today's progress only
- **Calendar** — Apple Watch-style month view with mini rings per day  
- **Streaks** — consecutive perfect days, loss aversion built in
- **Levels** — Starting → Building → Consistent → Committed → Disciplined → Legend
- **Achievements** — 9 milestones unlocked by consistency
- **Friends** — unique Orbit ID, leaderboard sorted by streak, private spending
- **Finance** — full budget tracker with 35+ Nigerian expense categories
- **Dark mode** — full OLED black

## Privacy
All data is stored in `localStorage` on the device. No accounts, no servers, no tracking.
