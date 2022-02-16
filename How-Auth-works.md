SAML2 - is complicated, it is used my Microsoft. We need it to Authenticate through Seneca SSO.

In [`src/api/sso/src/token.js`](https://github.com/Seneca-CDOT/telescope/blob/master/src/api/sso/src/token.js) :

From Seneca we gather inormation `Fname, Lname, email..` - we know who you are when you log in firstTake the information, put it into JWT.
We make a claim, we are the issuer.

We also create roles: Seneca role (no info on you), Telescope (we have a record on you in database), admin. 

We create JWT using a secret. In Satellite we have middleware - functions like isAuthenticated(), isAuthorized() ...
Authentication - SAML stuff
If we sign the token the right way - we get into Supabase too.

## Sources:
Rough visual
![Screen Shot 2021-02-19 at 7 11 49 PM](https://user-images.githubusercontent.com/427398/108574827-5c35b400-72e6-11eb-8a47-b3d3ce781c16.png)

[Blog post](https://blog.humphd.org/not-so-simple-saml)

