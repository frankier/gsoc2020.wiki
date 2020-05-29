# Vitrivr pilot instance

Part of the project involves implementing an interface to posture or gesture search and deploying it for a test set of data from 2016 so it's easy for anyone to see how well it works in practice. The plan is to do this for 2016 NewsScape data. So an initial step is to create a Vitrivr instance and index for the 2016 data without the new indices as a baseline.

The process was basically just to write some scripts to do the stuff from [Vitrivr's Getting Started page](https://vitrivr.org/getting_started.html). Everything has to be done as an unpriviledged user, so rather than trying to Dockerise everything, we must fall back on the good old unix toolset: SSH, Bash and rsync to try to get some degree of repeatability in the setup. AdamPro is available packaged with its dependencies as a Docker image, which seemed like a good thing to use as a starting point. Singularity is installed on the VPS the pilot instance will be deployed to, which is called gallo, but I additionally used [udocker](https://github.com/indigo-dc/udocker/) to get a more Docker-like interface.

## Bugs in udocker

There were a couple of bugs in udocker: https://github.com/indigo-dc/udocker/issues/265 and https://github.com/indigo-dc/udocker/issues/267