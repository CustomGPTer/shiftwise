## Shiftwise 1.0.6

Fixes clocking in and out at the wrong times.

- A rough location reading on site (indoors, between buildings) no longer counts as leaving. Shiftwise now only accepts that you've left when the reading clearly puts you outside the site; an unsure one is checked with a precise fix first.
- While the leaving countdown is running, Shiftwise takes precise location checks. If you're still on site, the departure is cancelled and your shift carries on.
- When a departure is confirmed, it uses the time you first left, not the time it was confirmed.
- An old "on site" state left at another site no longer stops automatic clock-in.
- If the clock-in question can't be shown, the five-minute automatic clock-in still happens.
- Clock timers (the five-minute clock-in, the leaving countdown) now also use alarms that run while the phone is asleep.
- If site boundaries fail to register, Shiftwise retries at every health check instead of every six hours.
- Shifts → Review missed clocking events now also lists departures that weren't trusted and questions that couldn't be shown.

Installs over 1.0.5 and keeps all your shifts, sites and settings. Shifts already recorded at the wrong times need correcting with Edit shift.

Download Shiftwise.apk below, or from https://torusapps.com/shiftwise/
