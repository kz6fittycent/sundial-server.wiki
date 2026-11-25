# Parent Page

The page has the same tabs as Sundial's own window:

| Tab | What's there |
|---|---|
| **Today** | Time left, extra time, locks, usage, activity and recent events |
| **Hours and limits** | Allowed hours for each day, session and break lengths |
| **Location** | Where each computer is; see [[Location]] |
| **Parents** | Logins, passwords and two-factor sign-in |
| **Computers** | Add or remove a computer, and see which are online |

Choose a child at the top. The list shows every child on every computer, with how they're doing right now.

<img src="images/hours-and-limits.png" width="560" alt="The Hours and limits tab">

Each computer has the same information and controls as [Sundial's own page](https://github.com/kz6fittycent/sundial/wiki/Parent-Web-Page): time left, extra time, locks, hours and limits, usage and activity.

<img src="images/phone-dark.png" width="300" alt="The page on a phone in dark mode">

## When a computer is offline

The page shows the last thing it heard and when. The computer keeps enforcing its limits. Changes wait until it reconnects:

| Change | Waits up to |
|---|---|
| Marking a place | Only while online |
| Extra time, −15 min, end break, reset session | 30 minutes |
| Allow until, or a lock with an end time | That time |
| Lock until tomorrow's start, clear overrides | 12 hours |
| Hours and limits, location on or off, removing a place | 7 days |

A change that expires, or that the computer refuses, is noted beside the computer's name. Each change is applied at most once.

**Allow until** uses the server's time zone, so keep the server and the child's computer in the same one.
