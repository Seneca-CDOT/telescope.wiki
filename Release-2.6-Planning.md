# Release 2.6 Planning

# Multimedia Integration in Telescope
@dbelokon, @JerryHue?, 
> Multimedia integration: after working on the YouTube video aggregation feature, I kind of got attached to the overall feature set that was brought up in issue #1026. I kind of want to see the streaming preview to be on the actual website for real! I also need to extend the current YouTube aggregation that make it more usable. [blog post](https://dev.to/belokond/heading-for-telescope-26-4602)

- Add support for YouTube channel feeds to the sign-up flow
- [Make links in YouTube descriptions clickable](https://github.com/Seneca-CDOT/telescope/pull/2706) - [PR Opened - not ready](https://github.com/Seneca-CDOT/telescope/pull/2706)
- Make sure the feed-discovery service supports YouTube RSS feeds
- Start an MVP for including Twitch streams in Telescope
  - Twitch API integration in back-end?
  - MVP of Twitch component for front-end

# React Native Client 
@LuigiZaccagnini, @nguyenhung15913?, @tpmai22, @aserputov
- [Discussion Opened](https://github.com/Seneca-CDOT/telescope/discussions/2667)
- Integrate RN project into monorepo, integrate with existing project tooling
- Start an Expo CLI based project
- Get UI library installed
- Bare minimum feature set for a 2.6 RN client (think small!)
- Focus on how we ship this to Android and iOS devices (what has to be done for deployment?)
(we have so many people interested! lets get it rolling.)

# Sign-up, Sign-in
@joelazwar, @AmasiaNalbandian, @DukeManh
- Overlap with Supabase research and adding backend for users
- [Make a decision on whether to use Supabase or not, and whether it can be integrated with our SSO](https://github.com/Seneca-CDOT/telescope/issues/2555)
- If YES, integrate it into our Docker setup so we can run it locally
- Docs, scripts, config, etc. to help our dev team use it
- Rework JWT authorization to fit with Supabase
- [JWT signing](https://github.com/Seneca-CDOT/telescope/issues/1871) and [Auth JWT Passport strategy](https://github.com/Seneca-CDOT/telescope/issues/1869)

# Dependency Visualization

- Back-end code to gather dependencies from `pnpm` data

# Documentation
@sirinoks?
- What should we focus on?
- What actually needs to be documented?
- REST APIs

# Search
@AmasiaNalbandian, @JiaHua-Zou, @rclee91
- [Advanced Search back-end Tests (probably most important to land first)](https://github.com/Seneca-CDOT/telescope/issues/2621)
- [Advanced Search UI](https://github.com/Seneca-CDOT/telescope/issues/1912)
- [Advanced Search back-end](https://github.com/Seneca-CDOT/telescope/issues/2618)


# Tooling
@menghif, @DukeManh, @Kevan-Y (drag in his issues from blog)
- [Decide on a monorepo tool: turborepo or rushjs](https://github.com/Seneca-CDOT/telescope/issues/1778): [PR2721 - ready!](https://github.com/Seneca-CDOT/telescope/pull/2721)
- Start migrating our monorepo to use it.  How can we do this in stages?  Where to start?
- [See if we can bring Satellite into the Telescope repo](https://github.com/Seneca-CDOT/telescope/issues/2677)

# Microservices

- Make a plan for removing the legacy backend
- What does the parser service need done to it so we can use it?
- Tests

# Front-end
@TueeNguyen, @sirinoks, @menghif
- [Finish mobile view for GitHub info](https://github.com/Seneca-CDOT/telescope/issues/2373) - [PR Open - pending changes](https://github.com/Seneca-CDOT/telescope/pull/2716)
- [Implement better dark-mode code colours with Highlight.js](https://github.com/Seneca-CDOT/telescope/issues/2377)

# Maintenance
@tcvan0707, @sirinoks, @JerryHue, @TDDR
- [Bugs with Git and GitHub version info on Telescope home page](https://github.com/Seneca-CDOT/telescope/issues/2650), and [wrong commit SHA in staging](https://github.com/Seneca-CDOT/telescope/issues/2697)
- [GitHub rate limiting in Dashboard](https://github.com/Seneca-CDOT/telescope/issues/2591)
- Dependency updates for Telescope and Satellite
- [Extract ElasticSearch and expose from Satellite to all microservices](https://github.com/Seneca-CDOT/telescope/issues/2578)
- Create GitHub Projects for the areas of work we'll be focused on in the coming releases, triage issues/PRs into them
[Discussion Opened](https://github.com/Seneca-CDOT/telescope/discussions/2704)
- [Slimming Telescopes Docker Images](https://github.com/Seneca-CDOT/telescope/issues/2526)
- [Automate Docker builds with ACtions](https://github.com/Seneca-CDOT/telescope/issues/1743)
