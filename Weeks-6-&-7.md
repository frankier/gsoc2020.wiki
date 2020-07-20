I fell off the wagon writing these every week so this is an update for the last 2 weeks.

## Week 6

Week 6 was mainly spent trying to set up the Vitrivr test instance -- mostly focused on running the extraction of already existing features in the Case HPC environment. I got as far as trying a bunch of things including SSH tunneling to the database running on the VPS machine in before coming up with a reasonable approach, but not executing it yet. An overview is in the GitHub issues of Cineast: https://github.com/vitrivr/cineast/issues/103#issuecomment-657206198

Hopefully I will be able to feed back my experiences into some documentation for Vitrivr/Cineast later on.

Some time was also spent trying to get the tracking code and embedding training running on the cluster. I haven't yet succeeded at either.

I also noticed that Kyle Pham was doing stuff with OpenPose JSONs on the cluster. I contacted him and added an importer to [SkelShop](https://github.com/frankier/skelshop) in the hope that we can pool resources and use it as a place to put utilities for dealing with skeleton data. For example, he will need to align OpenPose skeletons with existing skeleton data/bounding boxes which is a common task which would also be useful for preprocessing data for gesture recognition. I'm hopeful that I may be able to get some buy-in across Red Hen for a common format/tooling.

At the end of this week I decided to change direction a bit. Basically progress had become quite slow with quite a lot of time spent in long debugging cycles. It seems the full aims of the original proposal are no longer reasonable given my current knowledge of the obstacles and the time left. Therefore I now aim to (in order of priority):

1. Literal pose search based on a simple sum of distance of keypoints of normalised (scaled/rotated) skeletons
2. Vitrivr test instance set up on VPN with index of 2017 NewsScape
3. Pose embeddings trained
4. Pose embeddings integrated into Cineast and offered as alternative alongside simple keypoint distance function (can choose between literal/semantic search)
5. Tracking on 2017 data
6. Self-similarity matrix based segmentation on 2017 data
7. Gesture embeddings and the kitchen sink

I expect to finish *at least* points 1-4 and think a scenario in which I can do 5-6 too is realistic. I don't expect to be able to tackle 7 -- although obviously will if things start going exceptionally well.

## Week 7

As per the plan, I started to work on the front end in Vitrivr-NG. The main work on the UI side is to capture images from the webcam, send them to Cineast and get skeletons back which can then be displayed superimposed upon the photo. There's also selecting what type of normalization we would like. I managed to tackle the first part this week.

This took some time since I only had a quite passing familiarity with the Vitrivr-NG/Cineast code bases and no prior exposure to Angular. Luckily, despite being a bit low on high level/getting started documentation the projects are well structured + have docstrings. I have started using InteliJ, which is what the other Cineast developer use, which has helped quite a lot. Previously I've used Neovim (and occasionally VS Code) which works fine for Python, but would need quite a bit of customization to efficiently navigate a boilerplate-heavy Java project.

I also had some segfaults to debug -- which is a danger of binding to C++ (the OpenPose API has proven to have quite confusing ownership).

Here's a screenshot of where I got to by the end of the week:

![](https://user-images.githubusercontent.com/299380/87915187-75d5fb00-ca7a-11ea-8db5-cf95c7bd2ad5.png)