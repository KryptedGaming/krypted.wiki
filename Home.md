# Krypted Authentication
## Structure
The web application is broken into modules in the following schema:
* Core modules (e.g core)
* Game modules (e.g games/eveonline)
* Modules (e.g modules/discord and other integrations)

Modules can run on their own, given that they are supplied the core modules. Ideally moving forward, all dependencies that Core has on other modules will be optional (whether or not the module is loaded or not). 

## Architecture Guidelines
The goal is to avoid huge batch calls and keep a constant stream of background tasks so that we don't end up with states where nuke server resources. 

To give you an idea of what I'm talking about, instead of running a huge method that goes through all of the users and does a ton of processing, I'd rather do a huge method that throws tons of user tasks on a queue, which are slowly chipped away by workers.

Multiple queues are handled for rate limits, things like Discord and Discourse only need one worker running concurrent threads while I just slap a rate limit on the particular task methods.

## Developing Modules
Modules (app/modules) are for third-party service integrations like Discord, Discourse, and Teamspeak, as well as standalone "plugins" for auth.

Essentially, their main purpose is to sync groups, users, and permissions across a multitude of platforms. For Discord, this means creating and updating server groups, as well as assigning groups to users. 

The standard for modules has come a long way, if you're looking to develop a module, you'll essentially need to follow this structure:
* Inherit the ModuleUser and ModuleGroup class from core
* All API wrappers go into a `client.py` file, this is sort of the first line of abstraction
* All actual calls that do things like update users need to be made as celery tasks in `tasks.py`
* All `tasks.py` need to handle the responses from `client.py` (e.g ratelimit, 404, etc)
* SSO methods need to be in `views.py`

The goal is to spread out all of the logic and make it so that each module can have their own *rate-limited queue* on celery, with a single worker running concurrency depending on the rate limit.