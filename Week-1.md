This week was mostly spent continuing on the [pose data pipeline](https://github.com/frankier/gsoc2020/wiki/Pose-data-pipeline).

## Singularity containers

I templated the [OpenPose Singularity container from previously](https://github.com/frankier/gsoc2020/wiki/OpenPose-Singularity-container) so that it could run off [my OpenPose fork](https://github.com/frankier/gsoc2020/wiki/Pose-data-pipeline). I also created a Singularity container for the `skeldump` skeleton dumping program.

## Pose extraction and tracking pipeline

Since I opted for black box tracking on top of OpenPose skeletons, it became obvious that the best solution might take some tuning. So as to get OpenPose running on production data as quickly as possible, I decided to first dump the raw data so that black box tracking can be performed on it later on, or even more than once. This also follows the principle of splitting up slow and fast bits of the pipeline. Running OpenPose is by far the slowest part, so it's nice to be able to rerun black box tracking whenever we want. I also [wrote some rough docs of this format](https://github.com/frankier/gsoc2020/tree/master/skeldump#format).

## Pretrained embeddings from lighttrack and manual embeddings

Part of the way the black box tracking works is by reidentifying lost skeletons by using pose similarity. This is based on [lighttrack](https://github.com/Guanghan/lighttrack) who trained a GCN on the [posetrack](https://posetrack.net/) pose tracking dataset to put skeletons of the same person from adjacent frames nearby and different people far away in the embedding space. This was trained with contrastive loss, rather than triplet loss as I am planning to use. I spent some time converting OpenPose skeletons to PoseTrack skeletons both for the tracking code, but also so these embeddings can be used as a baseline/point of comparison to the new embeddings later on.

The PoseTrack skeletons are full body skeletons. In the NewsScape data set, most of the studio shots show people above the waist. So that black box tracking can potentially work in these situations and also as another baseline to compare with later on, I tried to come up with a manual skeleton distance measure. The idea is:

1. Get the intersection of joints between the two skeletons
2. If |intersection|/|union| is < 0.5 return infinity at this point
3. For all the joints in the intersection, for both skeletons, find all joints that connect limbs, and find the angle between all pairs of these limbs. This is our angular embedding.
4. Get the differences between the angular embeddings as an vector.
5. Append to this vector how many times bigger the larger skeleton's reference is than the smaller (the reference might be the trunk of the body, or the width of the shoulder, or... depending on what's available in the intersection) and subtract 1
6. The final distance is the norm of this vector

Although this is a fairly simple scheme (and could probably be improved already) one nice thing is that it can work with arbitrary partial skeletons.

## Shot segmentation and tracking

Generally we just want to track people within a single shot. Otherwise I started out by seeing if I could perform shot segmentation using only skeleton information. This sort of works, but it's fairly clear that it can be done better using video data. Luckily I found [PySceneDetect](https://github.com/Breakthrough/PySceneDetect). It can be running to get a list of scene boundaries and the frames where they occur. Tracking can then be performed only within these shots.

## Next steps

Next I will focus on preprocessing the various pose dataset starting from the hand dataset. I believe this work will converge with the hdf5 format in `skeldump`. As a background task I will continue to work towards getting the skeleton dumping running on the first month of 2016 NewsScape (should be mainly writing some more Snakemake and slurm scripts_.