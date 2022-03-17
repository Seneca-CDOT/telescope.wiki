## Sheriffs of the week
 - [Joel Azwar](https://github.com/joelazwar)
 - [Roxanne Lee](https://github.com/rclee91)

## Meeting
- Asking everyone to update on their focus for 2.9
---

[Jerry](https://github.com/JerryHue) : Dependency service
- [#3215 Use Postgres to store GitHub data](https://github.com/Seneca-CDOT/telescope/issues/3215) 
    - Main focus: lay the foundation for the data, extend it for Redis for the dependency service to use
    - Will probably not wait for the Parser service to get started
---

[Joel](https://github.com/joelazwar) - JWT
- [#2979 Find a solution for storing and using secrets in production](https://github.com/Seneca-CDOT/telescope/issues/2979)
    - Secrets stored in the host (docker)
    - similar to secrets with GitHub actions
    - goal is to embed a secret into docker
---

[Diana](https://github.com/dbelokon) - Youtube, Front-End
- [#2680 Create a YouTube summary information bar for YouTube video posts](https://github.com/Seneca-CDOT/telescope/issues/2680)
- [#3073 Have a bookmark for where you left off on Telescope ](https://github.com/Seneca-CDOT/telescope/issues/3073)
- [#3193 Fix image profile flickering on star field](https://github.com/Seneca-CDOT/telescope/issues/3193)
- [#3194 Profile pictures become too big in smaller screen sizes](https://github.com/Seneca-CDOT/telescope/issues/3193)
---

[Duke](https://github.com/Dukemanh) - Supabase, Sign Up, e2e tests
- Supabase causing end to end test fails - causes still currently unknown
---

[Roxanne](https://github.com/rclee91) - Search/ElasticSearch
- Autocomplete for 2.9
- Backend and tests - [#1417 ](https://github.com/Seneca-CDOT/telescope/issues/1417), [#3224](https://github.com/Seneca-CDOT/telescope/issues/3224)
- Search service and tests - [#3225](https://github.com/Seneca-CDOT/telescope/issues/3225)
- Front-end - [#3226](https://github.com/Seneca-CDOT/telescope/issues/3226)
---

[Francesco](https://github.com/menghif) - NGINX
- [#2993  Share single nginx container for all static sites](https://github.com/Seneca-CDOT/telescope/issues/2993)
- [PR#3237 - Fix #2993: Share single nginx container for all static sites](https://github.com/Seneca-CDOT/telescope/pull/3237)
---

[Tim](https://github.com/TDDR) - Docker
- skimming the feed discovery docker images
- [#3189 Migrate staging and production to docker.cdot.systems based images](https://github.com/Seneca-CDOT/telescope/issues/3189)
- [#2801](https://github.com/Seneca-CDOT/telescope/issues/2801)
    - leave for post 3.0  (not blocked, not really a priority) 
    - closed to make a second issue for the final task
---

[Anatoliy](https://github.com/aserputov) - ESLint, Ssupabase, Docker
- [#2822 Supabase backup strategy](https://github.com/Seneca-CDOT/telescope/issues/2822)
- [#1668 Apply Dockerfile best practices from Snyk recommendations](https://github.com/Seneca-CDOT/telescope/issues?q=is%3Aissue+is%3Aopen+1668)
- [#2591 Add UI to deal with GitHub rate limiting in Dashboard](https://github.com/Seneca-CDOT/telescope/issues/2591) 
    - probably not a priority for 2.9
- [#2648 See if we can use CloudFlare](https://github.com/Seneca-CDOT/telescope/issues/2648)
    - Still undergoing research
---

[Thanh](https://github.com/tcvan0707) - Docusaurus, Documentation, Parser
- Focusing on fixing up documentation and Docusaurus
- Docusaurus issues: 
    - [#2924 Add Docusaurus website to Docusaurus Site Showcase](https://github.com/Seneca-CDOT/telescope/issues/2924)
    - [#2987 Home Page for Docusaurus needs to be updated ](https://github.com/Seneca-CDOT/telescope/issues/2987)
    - [#3048 Docusaurus broken links](https://github.com/Seneca-CDOT/telescope/issues/3048)
    - [#3180 Update Telescope Overview docs and remove broken links](https://github.com/Seneca-CDOT/telescope/issues/3180)
    - [#3208 Solve peer-dependency warnings on pnpm install](https://github.com/Seneca-CDOT/telescope/issues/3208)
- Will poke the people working on some documentation
- [#2777 Isolate legacy backend in src/legacy](https://github.com/Seneca-CDOT/telescope/issues/2777)
    - Helping with the Parser tests
---

[Kevan](https://github.com/Kevan-Y) - Docker, React Native
- [#1668 Apply Dockerfile best practices from Snyk recommendations](https://github.com/Seneca-CDOT/telescope/issues?q=is%3Aissue+is%3Aopen+1668)
    - PRs: [#3238](https://github.com/Seneca-CDOT/telescope/pull/3238), [#3239](https://github.com/Seneca-CDOT/telescope/pull/3239)
- [#3088 Add full OAuth2 capabilities to SSO services](https://github.com/Seneca-CDOT/telescope/issues/3088) 
    - probably not a 2.9 priority
---

[James](https://github.com/tpmai22) - React Native, Supabase
- [React native - Display posts](https://github.com/Seneca-CDOT/telescope/issues/2857)
    - Main focus to get posts loading into the mobile app
---

[Jia](https://github.com/JiaHua-Zou) - ESLint
- [#2909 Add Test for '409: Feeds exists' in SSO Service](https://github.com/Seneca-CDOT/telescope/issues/2909)
    - turn experiments into a test, see if we get the right 409 error or not
---

[Tue](https://github.com/TueeNguyen) - Parser, Docker, Supabase
- Parser tests
    - Stuck on e2e tests
- Dockerizing Parser shouldn't be too hard

---
## PRs

- [#3098](https://github.com/Seneca-CDOT/telescope/pull/3098) 
    - Waiting for secrets in the docker images

- [#3149](https://github.com/Seneca-CDOT/telescope/pull/3149)
    - Waiting on one more review

- [#3026](https://github.com/Seneca-CDOT/telescope/pull/3026)
    - Moved to 3.0 alpha

- [#3190](https://github.com/Seneca-CDOT/telescope/pull/3190) 
    - broken by helmet (mentioned in [#3212](https://github.com/Seneca-CDOT/telescope/issues/3212))
    - emphasis on renovate bot PRs, anything that is a major bump is almost always gonna break us, we should always be very careful 

- [#3220](https://github.com/Seneca-CDOT/telescope/pull/3220) and [#3228](https://github.com/Seneca-CDOT/telescope/pull/3228)
    - Currently a bug with pnpm workspaces
    - May be the cause of ESLint errors
    - Needs further investigation

- [#3169](https://github.com/Seneca-CDOT/telescope/pull/3169) 
    - nextjs-auth

- [#3040](https://github.com/Seneca-CDOT/telescope/pull/3040) 
    - Need a single method to call in the Parser to shut everything down
    - Figure out which pieces of this need to be shutdown
    - set up a meeting to focus dealing with this

- [#3137](https://github.com/Seneca-CDOT/telescope/pull/3137)
    - looking at comments and fixing it up 