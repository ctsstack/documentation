# Switchboard: one page for every service

*Status: in daily use as the status page of my services platform, which runs as Docker containers.*

## The problem

Multiple services comprise my development environment. A list of them kept by hand goes stale the day a service is added, and a status page that is wrong is worse than none.

## What I built

A small FastAPI service that shows every service on one page, with its live health and a link to it.

- **Discovery from the deployment itself.** Switchboard reads the platform's containers through the Docker API. Each service declares its own title, description and path as labels in the Docker Compose file.
- **Nothing is listed twice.** A new service appears on the page when it is added to the Compose file. There is no second list to maintain.
- **Live health.** Switchboard asks each service for its health and shows one of four states: ok, degraded, down or unmonitored.

## Key decisions and trade-offs

- **The Compose file is the manifest.** The page is a reader of that file's labels and owns no data of its own.
- **Fail closed.** A service that answers but does not report its status in the agreed form is shown as degraded, not ok. A healthy-looking page has to be earned.
- **Each probe is read by its declared meaning.** A third-party application is not forced to look like one of my services. My CRM, for example, reports "application up, database down" as its own degraded state.
- **One deliberate reach.** It uses Docker only to read the list of containers and their labels. That is its single dependency outside plain HTTP, and it is stated in the code.
- **Private.** The page is reachable only on my private network.

## My role

Creator and operator: I conceived it, specified it, directed the build, and run and support it. AI coding agents wrote the code to my specifications.
