# Pose data pipeline

After creating a [OpenPose Singularity container](https://github.com/frankier/gsoc2020/wiki/OpenPose-Singularity-container), the next thing to do is write some scripts and data formats to dump the skeletons for 2016 so we can use this as a starting point for skeleton based techniques --- but not so fast --- obstacles await!

## Python API

OpenPose's Python API claims to be able to do everything the C++ API can. However, this isn't entirely the case. In particular, it isn't possible to have OpenPose be responsible for input processing (synchronous/blocking input) and consume frames from Python. However, for the dumping script this is ideal since that way, much less data has to go through Python, meaning it's unlikely to ever bottleneck the pipeline. There's a couple of reasons for this, including that OpenPose's `openpose::Wrapper` is build around returning values by mutating inputs, which doesn't play nice with pybind11. I fixed these and some other issues in a pull request. [More info is available there.](https://github.com/CMU-Perceptual-Computing-Lab/openpose/pull/1593)

## NvCaffe + OpenCV 4.2

I wanted to run OpenPose with NvCaffe, but my distribution (Debian Bullseye) now packages OpenCV 4.2 which doesn't work out of the box. [Luckily the relevant changes are limited to renamed symbols.](https://github.com/NVIDIA/caffe/pull/588)

## Which model to use?

One line of argument in favour of OpenPose in general is that:

 * Pretrained models are available
 * There are a lot of keypoints on the models versus the alternatives that typically only have 15 or 18 point models -- this is important since any information not captured by the skeleton will be thrown away and therefore not reach the skeleton gesture embedding network

Starting from the assumption that we want lots of keypoints, there are two options:

 * Use the BODY_25 model, with the separate hand and face models, and allow OpenPose to stitch them together
 * Use the next unified BODY_135 model, which contains everything (but it's still labelled experimental)

## Tracking in OpenPose

After attempting to dump data from OpenPose, I ran into a problem:

> Person tracking (`--tracking` flag) is in experimental phase and only allows tracking of up
> to 1 person at the time. Please, also include the `--number_people_max 1` flag when using"
> the `--tracking` flag. Tracking more than one person at the time is not expected as"
> short- nor medium-term goal.

I had assumed that tracking was fully implemented in my initial testing of OpenPose but that was because the video I had tested on only contained a single person! Whoops! We do need some kind of tracking for this project, although there's an argument that it might need need to be that sophisticated/accurate since we're presumably mainly interested in querying talking heads rather than typically dealing with scenes with lots of people + motion + occlusions --- as long as we can robustly deal with simple cases & not introduce too many spurious person IDs --- and that any errors, such as swapping skeletons from scenes with lots of occlusions doesn't end up causing too much noise for later stages, we might be okay. On the other hand, for Red Hen's broader aims tracking is extremely important, up to the point where an ideal system would also do reidentification across scenes between shot changes --- which is far beyond the scope of this project. As potential data for this later work, it would be nice to have data that tracks people reasonable well within a single shot for the future if possible. Ideally, shot changes would be noted in the data too so it would be clear over which intervals person ids are stable.

So what are the options?

### Options which allow use of pretrained OpenPose models

The most simple approach is to only use skeleton data from OpenPose, treading everything else as a black box. We can match between frames using a simple nearest neighbour scheme. [A comment in the OpenPose issue tracker outlines this approach.](https://github.com/CMU-Perceptual-Computing-Lab/openpose/issues/15#issuecomment-444114537).

More sophisticated approaches make use of optical flow. This is what the tracking and person identification code in OpenPose, which has been disabled does --- hereafter referred to as old school OpenPose tracking. Let's try and enable it: https://github.com/frankier/openpose/commit/0b016d8c8a4caae6727d8c3841ee16b1c8c30964

The results are not great. The main problem is that many new person identifiers are introduced spuriously. To the point where it may harm the objective of keeping a stable person id for a single deliberate gesture. This old implementation within OpenPose performs person identification first, and then tracking. The old school person identification is based on greedy matching the previous frame's skeleton projected over optical flow and skeletons from OpenPose. I'm not clear why OpenPose's implementation doesn't work as well as the other two I am about to cover in this section, but I think part of the reason is that not Person d

An early approach in this family is [Detect-and-Track: Efficient Pose Estimation in Videos](https://arxiv.org/pdf/1712.09184.pdf). Supposedly one the best approaches within this family is given in [Simple Baselines for Human Pose Estimation and Tracking](https://arxiv.org/pdf/1804.06208v2.pdf). So, maybe this could be implemented for OpenPose, or otherwise used? The paper does not give an impression that it is necessarily that hard to implement (it even says simple in the title!). However, [none of the implementations implement the tracking component](https://paperswithcode.com/paper/simple-baselines-for-human-pose-estimation). In fact looking through the issues, there are lots of people asking questions about the tracking component, including people who seem to be part way along but have reached details not available from the paper. The authors have [used the same technique in later work --- but again not made this part available in their implementations](https://jingdongwang2017.github.io/Projects/HRNet/PoseEstimation.html).

Any of these approaches could be combined with post-processing e.g.:

 * Remove altogether shots with too many people or too many identifiers being produced
 * Try and somehow merge identifiers which are spuriously split
 * Track + record shot changes and reset identifiers at this point

To summarise the options here are:

 1. Black box approach with nearest neighbour
 2. Try and fix up the old school OpenPose tracking implementation on the assumption that it just needs a bit of parameter turning or bug fixed or something similar
 3. Try and replace and/or add to the old school OpenPose tracking to bring it in line with either *Simple Baselines for Human Pose Estimation and Tracking* or *Detect-and-Track* assuming that we can integrate OpenPose's person detector

I'm leaning towards 1 being reasonable on the grounds of simplicity and predictability in terms of time taken with 2 and 3 being somewhat tempting, but potentially quite a lot of work --- and hacking on C++ code which can be a bit slow going/painful at times --- and perhaps more work for inferior results when compared to:

### Options which would require retraining

Another family of options would be to retrain a network which deals with tracking in an end-to-end manner. [The OpenPose training data preprocessing pipeline is available](https://github.com/CMU-Perceptual-Computing-Lab/openpose_train/tree/master/training#single-network-whole-body-pose-estimation). And so it might be possible to drop the whole BODY_135 model into another implementation. On the other hand, this would only be possible if we can get person id tags onto this dataset.

One possibility would be to try and combine this with [research work done by the research lab behind OpenPose](https://cmu-perceptual-computing-lab.github.io/spatio-temporal-affinity-fields/) to make their affinity field based approach work over time.

Here's a dump of some other open source options which have some kind of tracking code available. I need to do a more comprehensive comparison before the next step but I will give some first impressions:

https://github.com/facebookresearch/DetectAndTrack

https://github.com/YuliangXiu/PoseFlow

https://github.com/Guanghan/lighttrack/ - Looks v. nice that it actually has pluggable components for: Keyframe Detector, Keyframe ReID Module and Pose Estimator - Might it be possible to integrate with OpenPose to avoid retraining?

https://github.com/lxy5513/cvToolkit/tree/master/pose_track/openpose_track - This is undocumented, experimental level code, but the idea is quite interesting - use OpenPose + track using pose embeddings embeddings like in skeletonmm -- it's quite like lighttrack but using only the ReID Module -- might be worth considering on simplicity grounds

More:

* https://paperswithcode.com/task/multi-person-pose-estimation

* https://paperswithcode.com/task/pose-tracking

* https://paperswithcode.com/sota/pose-tracking-on-posetrack2017

* https://github.com/MVIG-SJTU/AlphaPose/issues/508

### Summary of options

* Options based on OpenPose
  * Black box options
    * Nearest neighbour style approaches
    * Skeleton embedding approaches
  * Open box options
    * Fix/productionise flow-based tracking
    * Fix/productionise temporal affinity fields
* Outside of OpenPose
  * AlphaPose
  * LightTrack