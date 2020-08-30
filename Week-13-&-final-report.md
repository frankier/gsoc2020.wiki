**WIP**

# Week 13

## Pre-embedding hands

Pre-embedding the both hands for every pose of every frame of the 23 video Ellen DeGeneres collection took 2 hours on 4 V100 GPUs. Embedding the a whole year with the same resources would take about 3 weeks. The GPU utilization wasn't always at 100% so it's possible I/O was a bottleneck so there could be room for improvement which would certainly be nice if more pose types were to be embedded.

The importer works similarly to the pose and subtitle importers. I ran into an issue with netCDF-java and so it uses JSON instead (the files are around 4x as big) https://github.com/Unidata/netcdf-java/issues/460

## Orientations

I also finished the mirroring of poses as part of the query search. By default searches are orientation-sensitive, but they can be made orientation-insensitive.

# Final report

What's been done:

 * Tools for dealing with skeleton data in skelshop
 * Basic tracking
 * Overall plan and some validation of skeleton-based gesture search
 * Semantic hand posture search
 * Literal posture search
 * Import of Red Hen text and video data into a Vitrivr pilot 
 * Setting up the pilot instance for the Ellen DeGeneres dataset
   * Unfortunately you have to tunnel through SSH to Gallo to access it at the moment.

For more detail see the README.md in this repository: https://github.com/frankier/gsoc2020

What's not been done:

 * Running the tracking code on any of Red Hen's skeleton holdings
 * Implementation of gesture search
 * Implementation of semantic posture search beyond hands
   * The MPII dataset is probably not a very good one to use for this purpose. However, I believe my poor model performance was due to bugs in my preprocessing code: 
 * Setting up a pilot instance for the whole 2017 dataset

Known issues:

See https://github.com/frankier/skelshop/issues . Others may emerge in Vitrivr/Cineast.

What might a future project look like:

 * Making Vitrivr/Cineast from a multi-feature search engine into a truly multi modal search engine: https://github.com/vitrivr/cineast/issues/123
 * Semantic postures search beyond just hands
 * Gestures:
   * Either skeleton based, but this requires a pipeline; in my experience it's quite brittle in terms of integrating it into Cineast
   * Or video based, but the disadvantage here is that we might give up some control over our queries since we can't simply start subsetting keypoints to specify only part of a pose/gesture
   * One possible direction at the research level would be to try and combine these e.g. using a model with multiple outputs
 * Using richer gesture datasets with more information that just classes to improve metric learning

I would be interested in (co-)mentoring any future GSOC project in these directions as well as open-ended discussion about them.

# Big pull request tracker:

I consider my GSOC "feature-complete" -- however I would like to get these merged and so please do feed back if some extra work is needed to do so.

**JavaCPP:**

Make OpenPose usable from Java:

https://github.com/bytedeco/javacpp-presets/pull/898 Merged

**OpenPose:**

Make dumping skeleton data from Python efficient:

https://github.com/CMU-Perceptual-Computing-Lab/openpose/pull/1593 NOT merged

(Pretty much ignored -- it looks like CMU perceptual computing lab might have moved on from OpenPose -- not that surprising since it's quite old now.)

**Cineast:**

A few small PRs already been merged.

https://github.com/vitrivr/cineast/pull/140 NOT merged

**Vitrivr:**

https://github.com/vitrivr/vitrivr-ng/pull/42 NOT merged