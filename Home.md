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