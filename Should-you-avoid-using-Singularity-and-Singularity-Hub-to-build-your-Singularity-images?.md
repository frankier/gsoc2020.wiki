Update: Now that Docker has added usage limits, this is much less clear cut.

## The players

Singularity is a container runtime. Up to version 2, it was run as an academic project. With version 3, it is run as a commercial product which also targets enterprise customers.

[Singularity Hub](https://singularity-hub.org/) is a building service. The builders are run on Google Compute Engine. It is an academic project with some association with Singularity itself.

Docker is the brand name container runtime. They have a lot of venture capital and recognition.

Docker Hub is run by Docker (the company). It has a lot of containers available.

## Problems with Singularity

* No layer caching means builds always have to start from scratch
* `singularity pull` not resistant to thundering herd problem. The advice is to pull first and then run an sif. This is annoying since the program tempts you into using it incorrectly.

## Problems with Singularity Hub

* Very limited usage allowance
* Relatively low on features
* Build on commit does not work. However this may be for the best given the usage allowance.
* Minor papercuts like not being able to see the log while a build is in progress and the UI requiring a refresh to see if things have actually gone through correctly.
* Internal pulls included in usage allowance

## Solution: Just use Docker Hub?

One possibility would be to build using a Dockerfile + Docker hub, however there are differences between Docker and Singularity:

* entrypoint/cmd in Docker versus Singularity
* app in Singularity
* Singularity provides a hook "environment" which can run arbitrary bash before anything is run in the container. Useful for checking what is bound into container from the host and adapting the container based on that.

Outstanding question: Which of Singularity's features can be accessed from a Dockerfile?