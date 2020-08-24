## Semantic pose embeddings based on MPII

Here is the tensorboard from my attempts to train on the MPII pose dataset: https://tensorboard.dev/experiment/r6TNwi6IRjmxrbfggMb0ig/ (this also includes the hand data for comparison). As you can see, it didn't really work! I'm working off the assumption that this dataset is basically no good for this task. The underlying problems with the dataset is:

 * The labels are far too coarse and encompass activities with many different poses in them.
 * Even in so far as there are consistent poses, the smaller pose models may be quite disconnected from this.

That said, I would expect a slightly better result than this despite these problems, and so the problem may lay elsewhere: probably with the dataset preparation and preprocessing, since the rest of the training code is the same as for the hand dataset. With the remaining time so low, I'm not going to work any further on this.

## Reworking user interface

The current user interface is a bit busy and doesn't allow a pose to be picked from an image with multiple people nor is there room to add no-mirror/mirror information to the query dialog. I have started to replace the current approach with a wizard (or *stepper* in Material Design terminology). Here's a screenshot:

![Wizard screenshot](https://user-images.githubusercontent.com/299380/91023593-6741ad00-e5ff-11ea-894e-22a5ac7e218d.png)

## Hand detection

A problem with the current approach of querying with OpenPose is that hands are only detected when wrists are, which means there need to be a certain amount of connected body parts in the frame for a hand to be detected. This isn't so much of a problem for the news footage, where this is usually the case. However, given a user might want to query only a hand pose, we need some way to detect hands.

The procedure for this is like so:
 1. First use OpenPose to get the initial poses including hands attached to bodies
 2. For each hand, get a bounding box
 3. Use this pretrained model https://github.com/victordibia/handtracking/tree/master/model-checkpoint/ssdlitemobilenetv2 to get extra candidate hands
 4. Filter these for duplicates using non-maximum suppression https://docs.opencv.org/4.3.0/d6/d0f/group__dnn.html#ga9d118d70a1659af729d01b10233213ee
 5. Do more non-maximum suppression type stuff: filter out newly detected hands with a high IOU (intersection over union) with existing OpenPose hands
 6. Run OpenPose with each new bounding box treating it as a left and right hand.

That right! We don't know whether we're dealing with a left or right hand. This information isn't available in the skeletons themselves since a palm front hand is indistinguishable from a back front hand. Some palm detectors such as https://google.github.io/mediapipe/solutions/hands.html#palm-detection-model support outputting this information -- but I couldn't figure out how to integrate MediaPipe. For now, we will just ask the user!

## Hand embeddings into Cineast

I did some work to export the best hand posture embeddings to TorchScript and import it into Cineast, but this isn't yet integrated into a fully-fledged Cineast feature.

## Plan for last week

Cutting it kind of close here! However, all that is needed now is:

 * Finish off the hand detection
 * Finish off the hand embeddings
   * Make hand embedding query
   * Make hand embedding exporter in Python and importer in Java for the Ellen data set
 * Rework literal embeddings and hand embeddings so that left/right embeddings are put into in a separate tables
 * Finish off skeleton selection in user interface
 * Rework user interface so that user can query for mirrored versions too or not, and add some text to make this clear to the user what's going on (left/right mirror/no-mirror webcam/mirror -- it can all get a bit confusing unless presented nicely)
 * Remove code names like BODY_25 from user interface and replace with nicer descriptions