# Project Risks (and how to counteract them)

## Team cannot synchronize between backend and frontend.

To fix this, instead of letting everyone do their jobs separately. Members are encouraged to do "pair programming" - pairing up between one backend developer and another frontend developer. We did this and our work performance has gotten better.

## `htmx` messes up our HTML layouts/files.

`htmx` didn't mess up what the HTML files supposed to look like. It was most likely how the developers decided to use it. The downside of how we use `htmx` within our tech stack is that: with how Django supposed to return responses from server to client is by using "views." We didn't have to write htmx in Python-side anymore. We think about modularity of HTML files and decided to split some large chunks of HTML to smaller components.

## Do our team need to pay for hosting?

Yes, unfortunately, most **free (not trial)** hosting services does not provide what we required. (We required a server that allows Virtualization and usage of `docker-compose`)

Good thing is we did find a cheap but reliable hosting service already. We would use that to deploy our application.

## What about API ToS?

Unfornately, we do not have control over this but we speculate that the providers of API will not be changing anything about this API at anytime soon.