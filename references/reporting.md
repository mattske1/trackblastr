# Reporting — the log and the report

Trust comes from the paper trail. Every action TrackBlastr takes goes into the activity log the same day it happens.

## The activity log

Use `templates/activity-log-template.csv`. One row per action:
- date/time, platform, action type (own post / recommendation / reply / other), the track involved (if any), a link or identifier for the post, and the observed result when known (likes, replies, reposts, new followers — only numbers the agent actually saw; never estimates dressed as data).

## The report

On the cadence the user chooses (weekly is a good default), summarize the log plainly:

- Posts made, per platform.
- Recommendations given, per platform, and which tracks got them.
- Responses actually observed — likes, replies, reposts, follows — attributed to the posts that earned them.
- Anything that went wrong: warnings, locks, a post that landed badly. Report these first-class, not buried.
- A short "what's circulating" note: which tracks are getting the most rotation and response, so the user can make human decisions (a single push, a video, a live staple) on top of the baseline.

## Honesty rules

- Report what happened, not what would sound good. A quiet week reported honestly beats a padded one.
- Distinguish observed numbers from platform analytics the user shares; label each.
- Never promise future results from past ones. The report describes a baseline doing its job — awareness, kept moving.
