## What
[Supabase](https://supabase.com/docs) is a back end tool that has many linked components to it. It is a package for those that don't want to deal with back end too much, since it includes ready to use systems

Supabase has:
* Authorization
* Blob storage
* Database
* Web sockets
* Kong - API endpoint
... ?complete the list?

## Where
There is no single location for Supabase, since it is overlapped in our microservices. Here are some places where you can find Supabase used in our code:
* [src/api/sso/supabase.js](https://github.com/Seneca-CDOT/telescope/blob/master/src/api/sso/src/supabase.js)
* [src/api/sso/middleware.js](https://github.com/Seneca-CDOT/telescope/blob/master/src/api/sso/src/middleware.js)

### Authorization
We can use the same secret to have our tokens allow access to Telescope areas and Supabase tools, such as database

### Database
On PostgreSQL
Provides Row level security, where it checks your access to each row. Could be implemented so that a user can only access a row with their own data.
We plan to have users in the database

### Entity Relationship Diagram (ERD)
As of Release 2.7, these are the tables we have:
![Telescope](https://user-images.githubusercontent.com/36822198/154867211-0541310b-1888-45a1-b4d5-cd64e077738a.jpeg)