# Krypted Authentication
## Structure
The web application is broken into modules in the following schema:
* Core modules (e.g core)
* Game modules (e.g games/eveonline)
* Modules (e.g modules/discord and other integrations)

Modules can run on their own, given that they are supplied the core modules. Ideally moving forward, all dependencies that Core has on other modules will be optional (whether or not the module is loaded or not). 

## Module Convention
The "convention" for my modules has been something that I've been working on for over two years now, but ultimately they boil down to the following rules:
* Modules handle all of their own URLs, to be imported by core
* All raw API wrappers are placed in a `client.py` file, in an object (e.g `DiscordClient`)
* Raw API wrappers return responses, which are handled by `tasks.py`. Tasks handle the logic and retry if they hit ratelimits, etc.
* I like to break up `views.py` as I see fit. For example, EVE's SSO is separate than normal views