[TRIAGE MEETING - March 30th, 2021]
## Who was in the meeting: Royce, Abdul, Anton, Chris, David, Minh Huy, Yuan-Hsi, Josue, Duc Bui, Ilya, Mo

## Triage Leaders: Chris (Main Leader), Royce (Writing/Logging)

Pull Request [#2052]:
- env.development `ELASTIC_PORT` was commented
- reason it was commented was because it was not sure if it was needed, this pr uncomments it
- needs to be reviewed

Pull Request [#2046]:
- we abuse props within the search page and its components
- not ready for review at time of writing
- commits need to be fixed (got mixed up within another commit of a different PR)
- still a work in progress

Pull Request [#2040]:
- WIP
- current solution can be changed to be more efficient

Pull Request [#2035]:
- Blogs contain whitespace at the beginning of each post, needs to be fixed
- Needs to come to a consensus: team decision on how to proceed with the design
- Research needs to be posted within the issue or PR to explain the reasoning behind the change

Pull Request [#2033]:
- Looking for new solutions
- Problem is MDX and PWA can't both be exported: we are choosing between what plugin do we want more

Pull Request [#2032]:
- WIP
- End-To-End CI tests failing: need a longer time out period (post issue and follow-up PR)
- Abdul volunteered for the above

Pull Request [#2032]:
- WIP 
- 

Pull Request [#2027]:
- WIP
- Chris and Josue have been working on a solution
- Needs a follow-up meeting, trying to get this in today
- Needs reviews, Josue says that it is ready now

Pull Request [#2026]:
- Good to merge, just needs another review

Pull Request [#2022]:
- Possible move to Satellite?
- Let Chris finish the PR and push it before extracting it to Satellite

Pull Request [#2020]:
- Decided to close the PR and simply modify the existing environment setup documents

Pull Request [#2012]:
- Blocked on waiting for a PR, but it is a quick fix

Pull Request [#2011]:
- Anton will review and comment on the chore

Pull Request [#2000]:
- Just needs another approval and it will be good to go
- Abdul will review since he says the original issue is still not fixed

Pull Request [#2005]:
- Minh Huy is unsure whether his work is in the right direction
- Doesn't want to use Material.UI as suggested because it looks like a dropdown menu (not the intended look)
- Custom CSS allows for our style but trades the benefit of active maintenance from Material.UI
- Abdul will work with Minh on a solution
- Our current search design is not good on Mobile, a new design needs to be implemented
- Twitter's advanced serach design allows for more use out of Elastic Search (e.g. searching within a date range)

Pull Request [#1826]:
- WIP
- Bug needs to be filed 
- Waiting on Calvin to get back to the reviews

Pull Request [#1802]:
- Ilya will start working on it










