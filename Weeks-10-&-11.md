## Subtitles/OCR

I spent some time to import the subtitle and OCR available in NewsScape. Similar to the pose importing code, this uses existing segments and tries to associate the data with it after the matter. Each subtitle is associated with every segment which is overlaps.

## Cineast indexing

Indexing the 23 videos in the DeGeneres collection on 23 nodes took 34548 seconds ~= 1 hour 50 mins.

The 2017 section of NewsScape contains 6537 videos. An approximate estimate of indexing time assumes we can get access to 96 cpus, which is the default max per user on the cluster. This gives: 34548 * 6537 / 96 or almost 28 days = 4 weeks.

## Semantic embeddings

### First run

I ran an initial experiment with a few different parameters on the merged hand dataset: https://tensorboard.dev/experiment/0KECvpNtQYGObTLSri8cQg/

The different parameters tests are augmentation (yesaug/noaug) output embedding size (32, 64, 128) and metric learning loss (nsm/msl) normalized soft-max versus multi-similarity loss (using multi-similarity miner within a batch).

I managed to get this running after having some memory problems. PyTorch-lightning has a batch size finder that in theory should find the maximum batch size that can fit in memory. However, I am using Pytorch-metric-learning's tester which uses extra RAM. In the end I had to manually adjust the batch size.

Immediately obvious is that not using augmentation (noaug) causes overfitting pretty fast. This is as expected and was mainly just a sanity check. It will be removed in future runs.

There were a few other problems here to correct for later runs:

 * Some experiments haven't run because they kept getting assigned to a GPU with <16GB RAM and running out of memory. I have added a constraint so they always get assigned to big GPUs in the SLURM cluster now (-C in SLURM args or like so `"constraint": "gpu4v100|gpu2v100` within the Snakemake SLURM profile configuration https://github.com/frankier/skelshop/blob/master/contrib/slurm/embedtrain.clusc.json
   * Possibly I might've optimized for a 12GB GPU from the beginning -- especially given the P100s in the rider cluster only have 12GB of RAM  -- but it looks like this runs quickly enough that I should be able to get sufficient access to V100s to run everything. I suppose the lesson is choose which GPU you're targeting early on when running in a heterogeneous cluster. Obvious in retrospect!
 * There is early stopping here but it might be too aggressive. One reason is that since the metric learning objectives are sort of "surrogates" for the validation metrics being used, they are more likely to have noise during the training process than loss. The other, is that there is still an upward trend in these statistics when the training is stopped. Therefore it should be decreasing for a few epochs before stopping.
   * I will also check the mmskeleton repo at this point and see whether they have used lightweight regularization like a little bit of drop out or batchnorm and if so add this at this point.  
 * Validation loss should be collected along with the other validation stats for completeness.

### Second run

The tensorboard for the second development run is here: https://tensorboard.dev/experiment/oba3E0GiQx61m3YX884E5A/

Based on this I will opt for MSL since it seems more robust to embedding size, i.e. there isn't much to distinguish the best runs of NSM and MSL, but for worse embedding sizes MSL seems to do better than NSM.

I will just use the best checkpoint of msl-yesaug-64 as-is for the hand pose embedding.

64 seems like the best embedding size, but some of the fully body poses have quite a few keypoints, so I will include 64 and 128 for all variations of the body poses, leaving 2 * 5 = 10 experiments. Each of these runs took about 12 hours, and I seem to have reliably got access to 4 GPUs on the cluster, so training on body poses should take around 36 hours.