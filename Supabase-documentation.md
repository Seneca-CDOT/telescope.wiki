## What is Supabase
[Supabase](https://supabase.com/docs) is an application development software that provides different backend services:
* Authorization
* File storage
* Database (PostgreSQL)
* Realtime

## Access:
Currently, we're self-hosting Supabase (one of Supabase advantages) in our docker containers, the code can be found at `docker/supabase`. We're using: 
* Database
* Authorization

## Database
The Database is PostgreSQL and we're using its row level security feature. For example, in [04-telescope-schema.sql](https://github.com/Seneca-CDOT/telescope/blob/77e84337e5483cc08bb51e2eb02a90773954a583/docker/supabase/volumes/db/init/04-telescope-schema.sql#L59-L61), we only allow a user to edit his own record.


### Entity Relationship Diagram (ERD)
As of Release 2.7, these are the tables we have:
![Telescope](https://user-images.githubusercontent.com/36822198/154867211-0541310b-1888-45a1-b4d5-cd64e077738a.jpeg)