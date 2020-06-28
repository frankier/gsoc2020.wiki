This week I was finishing some things, and starting others, so there's not much to show. I did have various thoughts with which I will pad this entry with at the end!

## OpenPose JavaCPP preset

The beginning of this week was actually spent finishing off this task. [The PR was reworked and merged by the maintainer! Huzzah!](https://github.com/bytedeco/javacpp-presets/pull/898)

## Tracking

I revisited the black box skeleton-based tracking to generalise it so that it encompasses SORT/DeepSORT/Lighttrack style tracking.

Note that these techniques are not SOTA. For black box tracking [this is](https://arxiv.org/abs/1912.02323). If we're allowed to use optical flow then [this is a simple, close to SOTA approach](https://arxiv.org/abs/1804.06208).

Given it's not SOTA, I fear I may have slightly overworked this, but I have a least got to the stage of trying a couple of configurations and picking one that looks "not too bad" on real data so that I can run it on the data and move on to the next stage.

## Embedding visualisation

This is still WIP. I think it's worth it since it can be used to debug everything else. Without it I would be basically working blind.

## Thoughts & realisations

### Whoops! MPII had multi-labels

Each image in MPII has multiple labels. It turns out this make metric learning a bit tricky! Here is a good entry point to the literature. It's good because it is SOTA/recent but it also reviews the most important bits of earlier work reasonably thoroughly.

[Multi-Label Metric Transfer Learning Jointly Considering Instance Space and Label Space Distribution Divergence](https://ieeexplore.ieee.org/document/8598703/)

The other things I could do is abandon an explicit metric learning objective altogether, and just use the last layer of a classifier. This probably wouldn't work as well, but at least it's simple!

For multi-label classification the following might be useful:

* http://scikit.ml/index.html
* https://pytorch.org/docs/master/generated/torch.nn.BCEWithLogitsLoss.html

I will probably do the latter, on the basis that that way the rest of the pipeline is in-place in case there's time to improve it.

### Problems with representing poses with GCNs or as angles between connected joints 

After thinking about it for a while, I've come to the conclusion that both GCN and the manual embedding approaches may be a little misguided. From reading Bressem's notation system I propose that there's basically two meaning components of a gesture:

 1. How each limb is posed relative to its parents in a skeleton tree
 2. How either whole units (e.g. hand, finger) or individual joints/keypoints are positioned relative to each other (most commonly: touching; but also: placement in front of)

It seems that with the current approach we can do quite well with 1, but will not be able to deal very well with 2. For 2, we have quite a sparse situation (most pairs are not close/in contact most of the time) where we nonetheless may want to consider together all pairs of keypoints. TODO: reread GCN pose paper to check I haven't misinterpreted.

### Pose/gesture querying UI

Complex structures like posture, gesture as well as utterances of written languages can be broken down into pieces. For written language the atomic piece is the morpheme, and for English we simplify to considering stemmed words without losing very much in an IR context.

For specifying a posture or gesture, it's as important to specify what we're *not* querying. Or put alternatively, to specify invariants

 * Literal/semantic
   * Literal: equivalent of old school keyword search or in a modern context of "quoting" your query -- something more along the lines of the angle embedding
   * Semantic: equivalent of modern semantic/smart search -- result of metric learning on data
 * Included parts: head/trunk/arm/hand/leg/foot
   * Constraints to prevent combinatorial blowup/constrain to useful queries:
     * The wrists (so either the hands or arms) must be included
     * Trunk => head
     * All skeletons must be connected
   * Skeletons are either symmetrical or one-sided
     * For one-sided skeletons may also chose to limit query to left/right size only
 * For gesture:
   * Clipping recording at either side
   * Ability to choose one or more of: short/medium/long gestures which correspond to different parameters for segmentation algorithm

### Automatically determining which classes are relevant

So the nice thing about skeleton based pose/gesture recognition is that modifying our training data (which in some sense is how you really "program" deep learning models) becomes incredibly easy. We can easily subset the keypoints in our skeletons to create invariants. On the other hand, with many different skeleton types, it becomes a pain to do things manually. Is it possible then, to start with two classes and first look at some high level features and if the classes appear to be disjoint any any dimension, and if not, not pick negative examples between these two classes? Obviously this would be a bit limited since it doesn't considering interactions.

This may seem in conflict with traditional metric learning techniques such as "hard pair mining", however the problem is perhaps resolve when considering that we want to choose "easy" classes, and the make our metric distinguish between "hard" instances within the classes.