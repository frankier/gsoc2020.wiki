## Converting existing OpenPose dumps

At the beginning of this week, Peter Uhrig sent me an email:

>Just to be sure, you know we have tons of OpenPose output already. (Not sure you are using that.)

I was not aware! There is already a OpenPose 1.3 dump of the whole of 2017 with BODY_25 + hands and the Ellen 2014-11 development set with BODY_25 + hands + face. This second set has also been separately gesture annotated at some point (I think -- I do not yet have that data in hand).

These dumps are JSON dumps for each frame, obtained directly from OpenPose compressed into big archives. As such, they are quite slow to read from, so I set about converting them into the new HDF5 format. The Ellen dumps are simple zip files --- one per mp4 source file --- containing JSON frames from OpenPose. These were quite easy to convert.

The dump of the whole of 2017 is a bit more tricky. It is a tar file, containing many other tar.bz2 files. Each mp4 file's data is sharded across 10 tar.bz2 files based on the last frame number. Within each tar.bz2, frames are mostly in order, but within the tar things are quite out of order. The sharding means it's possible to decompress in parallel.

Unfortunately, some of the tar.bz2 files are corrupt. I didn't finish this whole task this week.

## Quicker stick visualisation

It takes about 2 hours to dump a 1 hour Ellen episode to a mp4 with superimposed stick models using the drawsticks command I developed last week (which I forgot to mention at the time. This could be a bottleneck in the development process since I could easily want to add other annotations and so on so I made a playsticks video player. I spent some time looking for alternatives but the main reason a dedicated video player is needed is that we need to ignore the normal, keyframed seeking mechanism of video file formats to get frame perfect seeking. As such to seek backwards this player starts from the beginning of the file and seeks forward again frame by frame. If this became a problem later on we could either use or imitate https://github.com/soft-matter/pims which indexes the key frames with exact frame indices as an initial step.

## Forays into segmentation

Watching the Ellen videos, it became obvious that my initial rule based approach to segmentation might not perform so well since sometimes just one hand goes up, sometimes hands go up and down and so on. In Musical Information Retrieval a self similarity matrix is commonly used for segmentation. The main idea is to detect the transition from one region of self similarity to another one region of self similarity where both regions are quite different.

There is a fairly in-depth treatment (from a music perspective) in Sections 4.2-4.4 of Fundamentals of Music Processing. Python notebooks are available at: https://www.audiolabs-erlangen.de/resources/MIR/FMP/C4/C4.html

This has also been applied to posture/gesture before. For example:

View-Independent Action Recognition from Temporal Self-Similarities Imran N. Junejo, Emilie Dexter, Ivan Laptev, and Patrick Pérez,Member, IEEE 2011

Where it was used for correlating the same action between multiple camera views. And an early paper covering the general framework:

10 January 2003
Media segmentation using self-similarity decomposition
Jonathan T. Foote, Matthew L. Cooper	

The idea here is to just look at the position of the wrists, and take distances between the vector (left x, left y, right x, right y)

I got far enough with this to validate the idea. It seems like with a bit of tuning this should be able to get acceptable candidate segments.

## Hand/body pose dataset preparation

I started on preparing the hand/body pose dataset. One thing needed is to align the different hand datasets. I tried to do this manually by annotating the different hand poses in the dataset with a modified Bressem notation, but this was slow and it was difficult to decide whether two poses were really the same class. It was an unfortunate dead end. Instead I will start by treating all classes as different and use a visualisation of a dimensionality reduced version together with the actual images to decide which pairs may be too difficult/not sufficiently distinct to use as negative examples.

## Singularity Hub

I ran out of builds on Singularity Hub by pulling in SLURM, which causes a download from every node. This meant I had to build locally until enough time passed. It's a bit annoying, and it might be nicer to use another services without usage limits/faster building. I made some notes here: https://github.com/frankier/gsoc2020/wiki/Should-you-avoid-using-Singularity-and-Singularity-Hub-to-build-your-Singularity-images%3F but I don't have time to investigate fully so will stick with Singularity Hub for the time being.