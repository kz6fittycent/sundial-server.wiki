# Parent Page

Each computer has the same information and controls as [Sundial's own page](https://github.com/kz6fittycent/sundial/wiki/Parent-Web-Page): time left, extra time, locks, hours and limits, usage and activity.

<img src="images/phone-dark.png" width="300" alt="The page on a phone in dark mode">

## When a computer is offline

The page shows the last thing it heard and when. The computer keeps enforcing its limits. Changes wait until it reconnects:

| Change | Waits up to |
|---|---|
| Extra time, −15 min, end break, reset session | 30 minutes |
| Allow until, or a lock with an end time | That time |
| Lock until tomorrow's start, clear overrides | 12 hours |
| Hours & limits | 7 days |

A change that expires, or that the computer refuses, is noted under the computer's name. Each change is applied at most once.

**Allow until** uses the server's time zone, so keep the server and the child's computer in the same one.
