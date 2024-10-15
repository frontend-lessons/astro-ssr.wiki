## Use case
Is an action performed by an _actor_ against a _system_; where the actor interacts through a user interface with the system and it processes the interaction information producing several results, some as an output (that uses to be delivered to the actor), some as a change of what is known as the internal state (what involves change of data stored and managed by the system) and some as the execution of tasks (what may involve calling external systems).

## Use cases in Astro
Astro conceives _use cases_ as HTTP Requests made by the browser against an [Astro application rendered "_on-demand_"](https://docs.astro.build/en/basics/rendering-modes/#on-demand-rendered), so the "actor" will be in general terms, the end-user using the browser.  
As a rule of thumb, Astro will focus in [rendering Pages](https://docs.astro.build/en/basics/astro-pages/) as the main result of the _use case_ started by the _actor_.  
  
In some other occasions, there won't be a render, cause the "actor" might be a Javascript code executed by the browser. When that happens Astro will focus in executing [a Server Endpoint](https://docs.astro.build/en/guides/endpoints/#server-endpoints-api-routes).  

## Use cases in this Project

### Main Use Cases
Are those _use cases_ involving the execution of other minor (aka "_SubUse Cases_") ones, where the main process becomes the _actor_.

#### Page Load
Happens whenever the browser navigates to a path in this project site domain which matches an [Astro Page Route](https://docs.astro.build/en/guides/routing/) for current project.  
In that case, the Authentication Middleware intercepts the request in order to check if the requested path matches a _private route_.

##### Private Page Load

#### Sign Up

##### OAuth Sign Up

#### Sign In

#### Sign Out

### Minor use cases

#### Opening a Session

#### Closing a Session

#### Requesting JWT

#### Revoking a JWT

#### Refreshing a JWT