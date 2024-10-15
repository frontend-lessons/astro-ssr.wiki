## What is a Middleware
In general terms a "middleware" is that logic executed as a pipe which acts whenever a Request is received and also when a Response is given. In other words, it pre-processes a Request before being processed and also post-processes a response.

## Middleware in Astro
In Astro the [middleware](https://docs.astro.build/en/guides/middleware/) must be declared as a Module called `middleware` and must be located in the [`src` folder](Src).  
This condition is satisfied by one of both: 
1. by having a `src/middleware.[js|ts]` file
1. by having a `src/middleware/index.[js|ts]` file

Astro allows middleware adding behaviours on Requests interception and also on Responses interception.  
First ones are accomplished by placing that behaviour logic before calling the `next()` function, and following ones after that call.

Furthermore, those logics can be divided into pieces, which consists in a sequence of [MiddlewareHandlers](https://github.com/withastro/astro/blob/main/packages/astro/src/%40types/astro.ts) where the request and produced response will be "piped-through".

## Middleware in this Project
In our case the middleware resides in the folder [`middleware/`](Middleware-(Code)), and is exported with the file [`middleware/index.ts`](../../blob/dev/src/middleware/index.ts)

If you take a look at the code of this file, you will see a sequence piping three middlewares called [`routes`](Middleware-(Code)#routes), [`auth`](Middleware-(Code)#auth), and [`response`](Middleware-(Code)#response).

```mermaid
flowchart TB;
    evt(( )) 
    stp((( )))   
    subgraph REQUEST PROCESSING
      direction LR
      subgraph Astro Server
        direction TB
        Request(Request received)
        Response[/Response/]
      end
      evt-->Request
      subgraph Middleware
        direction TB
        Routes{{RoutesMiddleware}}
        Auth[AuthorizationMiddleware]        
        Slzr{{ResponseMiddleware}}
      end
      Request-- event interception ---Routes
      Routes-->Auth
      subgraph Pages/Endpoints
          Processing[[Request processing]]
      end
    end
    Response-->stp
    Slzr-->Response    
    Processing-->Slzr
    Auth-->Processing & Slzr
```


### Request Interception Middleware
<details open>
<summary><h4 id="routes">Routes Middleware: Loads <code>context.locals.routes</code></h4></summary>
During the interception of request, first middleware (provided by the <a href="Middleware-(Code)#routes"><code>routes</code> file</a> loads the routes configured in the <a href="Private#routes"><strong>private</strong> <code>routes.json</code> file</a> into the <a href="https://docs.astro.build/en/reference/api-reference/#astrolocals"><code>context.locals</code></a>.<br/>This load makes those <em>routes</em> being available for the rest of <em>middlewares</em> and pages.  
</details>
  
<br/>
    
<details open>
<summary><h4 id="auth">Authentication Middleware: Manages user access to content</h4></summary>
Once private routes are available in the property <code>routes</code> at the <a href="https://docs.astro.build/en/reference/api-reference/#astrolocals"><code>context.locals</code></a> global object, the requested route is matched against those <em>private routes</em>.<br/>
If user is not logged in, this middleware (provided by the [`routes` file](Middleware-(Code)#auth)) responds directly with a redirection.
</details>

### Response Processing Middleware
<details open>
<summary><h4 id="response">Response Middleware: Adapts the response format to audience</h4></summary>
This middleware helps in the serialization of the <em>Response</em> content to the appropiate format infered from the <em>Request <code>Accept</code> header</em>.<br/>
There are some endpoints that are called via <code>fetch</code> and its <code>Accept</code> <em>header</em> reports the expectation of a <em>Response</em> agree with it, usually <code>application/json</code>.
</details>