This week was spent finishing up tracking as well as writing the training code for the embeddings. I used the model code from mmskeleton, but after some inspection of the framework code in mmskeleton/mmcv, I decided to use PyTorch-lightning as a framework. I chose it since it seems fairly lightweight ("mostly plain PyTorch") while still providing some important features for keeping track of experiments.

## Embedding visualisation and merging of datasets

I managed to get the embedding projector to work early this week, however, it turned out I wasn't able to pick out similar classes this way. In fact I would go so far as to say the resulting visualisation was not very useful beyond making a pretty demo. I think dimensionality reduction is a useful tool for inspecting embeddings, but as usual, good infovis is a time consuming task of its own requiring bespoke work to get tell a useful sotry. In the end I just used imagemagick to make a montage of one image of each class and was able to merge visually similar hand classes this way. Quite a lesson in just keeping it simple! I should at least be able to use this embedding projection code as a quite check in combination with various metrics later on.

## Whoops! No multilabels

I clearly had got a bit confused when I said MPII had multilabels. This is not in fact the case. In pursuing this incorrect path, I did find an interesting paper which I would like to share: https://arxiv.org/abs/1805.00932

This paper just uses softmax and sets each of k classes to have probability 1/k. It seems like it would combine nicely with normalised softmax as a very simple approach if I ever run into multlabels + metric learning again!

## Training code considerations

Some of the things taken care of in the training code:

 * Train/val/test split
 * Making sure each class is sampled evenly (using WeightedRandomSampler)
 * Augmentation from mmskeleton
 * Making sure left hands are flipped so the hand model always deals with right hands
 * Reducing body skeletons for partial skeleton models

There are a few conscious differences I made from mmskeleton's training. For example, unlike in mmskeleton I excluded the "score" channel since I think this could to be quite different between different camera setups, and therefore might be an irrelevant feature.

## Next

Next I will run the tracking and pose embedding training code on the cluster, just as soon as I can get the Singularity image building again! I will also work on a bit of manual parameter tuning of the training code. Simultaneously, I will start on writing webcam UI code for Vitrivr for pose queries. I will also return to working on setting up the Vitrivr pilot instance.