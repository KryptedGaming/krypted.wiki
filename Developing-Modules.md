Modules (app/modules) are for third-party service integrations like Discord, Discourse, and Teamspeak, as well as standalone "plugins" for auth.

Essentially, their main purpose is to sync groups, users, and permissions across a multitude of platforms. For Discord, this means creating and updating server groups, as well as assigning groups to users. 

The standard for modules has come a long way, if you're looking to develop a module, you'll essentially need to follow this structure:
* Inherit the ModuleUser and ModuleGroup class from core
* All API wrappers go into a `client.py` file, this is sort of the first line of abstraction
* All actual calls that do things like update users need to be made as celery tasks in `tasks.py`
* All `tasks.py` need to handle the responses from `client.py` (e.g ratelimit, 404, etc)
* SSO methods need to be in `views.py`

The goal is to spread out all of the logic and make it so that each module can have their own *rate-limited queue* on celery, with a single worker running concurrency depending on the rate limit.