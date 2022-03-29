# Sheriffs:
- Hung Nguyen https://github.com/nguyenhung15913
- Tue Nguyen https://github.com/TueeNguyen

# List of features:
#### Finish the Parser service and remove the Legacy Backend 
- Steps to finish: Check Parser's docker healthcheck, isolate backend
- Obstacles: removing backend could be difficult
- Related issues: [2777](https://github.com/Seneca-CDOT/telescope/issues/2777)

#### Finish our monorepo tooling (eslint, tests, pnpm, etc), and fix edge cases we're hitting now 
- Steps to finish:
- Obstacles:
- Related issues: [2913](https://github.com/Seneca-CDOT/telescope/issues/2913),   

#### Finish Dockerfile/Image optimizations and use our new Docker Registry for all of our images and deployments 
- Steps to finish: Fix M1 bug, fix e2e test , fix feed planet bug. Figure out if buildx can use docker-slim. 
- Obstacles:
- Related issues: [1668](https://github.com/Seneca-CDOT/telescope/issues/1668), [2526](https://github.com/Seneca-CDOT/telescope/issues/2526), [3017](https://github.com/Seneca-CDOT/telescope/issues/3017) not in high priority, [2877](https://github.com/Seneca-CDOT/telescope/issues/2877), [2812](https://github.com/Seneca-CDOT/telescope/issues/2812)

#### Ship and finish the first version of the Docusaurus docs, including docs on anything that the next set of students will need 
- Steps to finish:  Waiting for home page, 
- Obstacles:
- Related issues:[3048](https://github.com/Seneca-CDOT/telescope/issues/3048), [2993](https://github.com/Seneca-CDOT/telescope/issues/2993),[2987](https://github.com/Seneca-CDOT/telescope/issues/2987), [2924](https://github.com/Seneca-CDOT/telescope/issues/2924)

#### Get an Alpha (i.e., usable to read posts) version of the React Native App shipped 
- Steps to finish: Adding api call to footer (shift focus to work on render posts)
- Obstacles:
- Related issues: [2857](https://github.com/Seneca-CDOT/telescope/issues/2857), [3203](https://github.com/Seneca-CDOT/telescope/issues/3203), [3081](https://github.com/Seneca-CDOT/telescope/issues/3081), [3343](https://github.com/Seneca-CDOT/telescope/issues/3343)

#### Fully integrate Supabase into our front-end and back-end in production, and stop using the Wiki Feed List 
- Steps to finish: Waiting for secret .env for staging + production before putting supabase on production. Change parser to work with supabase. Figure out how front-end uses Feed from Posts to remove it to use supabase instead
- Obstacles: 
- Related issues: [3327](https://github.com/Seneca-CDOT/telescope/issues/3327), [3325](https://github.com/Seneca-CDOT/telescope/issues/3325), [3081](https://github.com/Seneca-CDOT/telescope/issues/3081), [3033](https://github.com/Seneca-CDOT/telescope/issues/3033), [2979](https://github.com/Seneca-CDOT/telescope/issues/2979), [2966](https://github.com/Seneca-CDOT/telescope/issues/2966), [2951](https://github.com/Seneca-CDOT/telescope/issues/2951),[2913](https://github.com/Seneca-CDOT/telescope/issues/2913), [2877](https://github.com/Seneca-CDOT/telescope/issues/2877), [2861](https://github.com/Seneca-CDOT/telescope/issues/2861), [2822](https://github.com/Seneca-CDOT/telescope/issues/2822),, [1907](https://github.com/Seneca-CDOT/telescope/issues/1907), [2814](https://github.com/Seneca-CDOT/telescope/issues/2814)

#### Use our front-end Sign-up flow for adding new users/feeds 
- Steps to finish: Need more discussions
- Obstacles:
- Related issues: [2909](https://github.com/Seneca-CDOT/telescope/issues/2909), [3059](https://github.com/Seneca-CDOT/telescope/issues/3059)

#### Finish Search/ES improvements 
- Steps to finish: We're using supabase query to query github info instead of putting them into elasticsearch
- Obstacles:
- Related issues: [1260](https://github.com/Seneca-CDOT/telescope/issues/1260), [2832](https://github.com/Seneca-CDOT/telescope/issues/2832), [2833](https://github.com/Seneca-CDOT/telescope/issues/2833), [3211](https://github.com/Seneca-CDOT/telescope/pull/3211)

#### Finish YouTube/Twitch feed integration 
- Steps to finish: 
- Obstacles:
- Related issues: [3035](https://github.com/Seneca-CDOT/telescope/issues/3035), [2843](https://github.com/Seneca-CDOT/telescope/issues/2843), [2676](https://github.com/Seneca-CDOT/telescope/issues/2676), [2834](https://github.com/Seneca-CDOT/telescope/issues/2834), [3225](https://github.com/Seneca-CDOT/telescope/issues/3225)
#### Finish dependency service so that it's usable by the next set of students in the fall for finding bugs to work on 
- Steps to finish: 
- Obstacles:
- Related issues: [3331](https://github.com/Seneca-CDOT/telescope/issues/3331), [2829](https://github.com/Seneca-CDOT/telescope/issues/2829), [2828](https://github.com/Seneca-CDOT/telescope/issues/2828)