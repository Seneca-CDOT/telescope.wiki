#### People in the meeting:
Yuan, Abdul, Anton, Chris, Dave, Ilya, Minh, Mo, Royce

#### Leading meeting:
Minh
#### Taking notes:
Yuan

---

### Talk before meeting
1. netlify has been turned off, things are on vercel now
2. rebase needed in PRs due to this netlify-vercel situation
3. dependabot has been paused for now, it triggers too many CI action
4. Dependencies will be updated manually till dependabot is back

### PRs
- [1747 Remove Release-it.json](https://github.com/Seneca-CDOT/telescope/pull/1747)
    - Got the reviews and got merged.
- [1746 Port error page to next](https://github.com/Seneca-CDOT/telescope/pull/1746) 
    - waiting for page component
    - road blocker: proxy object in typescript might not be doable; assignee wants to remove it
    - plan: find other team members for help
- [1745 fix search results bugs](https://github.com/Seneca-CDOT/telescope/pull/1745) 
    - Outside contributor, been working on this for a while, needs reviews
- [1741 Triggering search via URL](https://github.com/Seneca-CDOT/telescope/pull/1741) 
    - Keep following up, but basically good to go
- [1696 Braille Spaces & Empty Paragraphs removal](https://github.com/Seneca-CDOT/telescope/pull/1696) 
    - Needs re-review
- [1695 Initial Typescript and Nextjs Documentation](https://github.com/Seneca-CDOT/telescope/pull/1695) 
    - Ready to go, but it's good to get feedback and review from team
- [1674 Moved ToggleThemeButton to Header and persist preferred theme value to localStorage](https://github.com/Seneca-CDOT/telescope/pull/1674) 
    - Needs more reviews
- [Slack Integrations](https://github.com/Seneca-CDOT/telescope/pull/1530); [Slack Integrations Docker Events](https://github.com/Seneca-CDOT/telescope/pull/1472) 
    - Not top priority for now, still in progress
- [1373 Set picture in post as their natural size](https://github.com/Seneca-CDOT/telescope/pull/1373) 
    - Been waiting for the new porting, needs to get it started. Move to 1.8

### Issues
- [1252 Reduce log spam](https://github.com/Seneca-CDOT/telescope/issues/1252)
    - Mo will be pushing a new PR to solve this issue
- [1695 Initial Typescript and NextJS Documentation](https://github.com/Seneca-CDOT/telescope/pull/1695)
    - PR is waiting for review
- [1592 Update deps from 1.5 release](https://github.com/Seneca-CDOT/telescope/issues/1592); [1588 Update highlight.js](https://github.com/Seneca-CDOT/telescope/issues/1588)
    - Since dependobot is shut down for now, Yuan and Anton will do these updates manually instead
- [1415 "No search results" message shows up before searching anything](https://github.com/Seneca-CDOT/telescope/issues/1415)
    - Asking the outside contributor DuckManh if he's interested in working on this
    - If we see relevant bugs, we can assign to people who have been working on this
- [1412 Deal with inline images being streched](https://github.com/Seneca-CDOT/telescope/issues/1412)
    - Linked to PR [1373](https://github.com/Seneca-CDOT/telescope/pull/1373), needs to start working on this
- [1651 [next] Style the newly added About page](https://github.com/Seneca-CDOT/telescope/issues/1651)
    - Assignee just started working on it, it will be done in release 1.7
- [1655 Remove unnecessary title and meta tags](https://github.com/Seneca-CDOT/telescope/issues/1655)
    - Assignee just started working on it, it will be done in release 1.7
- [1642 Add a User service, with database for user, feed info, drop planet feed list](https://github.com/Seneca-CDOT/telescope/issues/1642)
    - Still work in progress, will need to be moved to 1.9 release
- [1733 Switch front-end to next.js](https://github.com/Seneca-CDOT/telescope/issues/1733)
    - Everyone in the team should take a look at it, looking for bugs, making sure we didn't miss anything
- [1691 [next] Create a Layout (i.e. Pagebase) for informational pages (error, about, future docs, etc)](https://github.com/Seneca-CDOT/telescope/issues/1691)
    - Working in progress, will be shipped in this release
- [1674 Fixed #1641: Moved ToggleThemeButton to Header and persist preferred theme value to localStorage](https://github.com/Seneca-CDOT/telescope/pull/1674)
    - Review needed
- [1609 Update the default FRONTEND env variable value to Next](https://github.com/Seneca-CDOT/telescope/issues/1609)
    - Mo's PR has fixed this issue, close the issue.
- [1316 [Meta] Port existing GatsbyJS code to Next.js](https://github.com/Seneca-CDOT/telescope/issues/1316)
    - Should be able to close on Fri, just a checklist and reminder
- [1741 triggering search via URL](https://github.com/Seneca-CDOT/telescope/pull/1741); [1630 Triggering search through URL doesn't work](https://github.com/Seneca-CDOT/telescope/issues/1630); [1745 [SearchResults] - fix search results bugs](https://github.com/Seneca-CDOT/telescope/pull/1745)
    - waiting for their PR to get rebased

---

#### Leading next week triage meeting: 
Ilya
#### Taking notes for meeting: 
Abdul