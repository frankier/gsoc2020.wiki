These two weeks I spent mainly working on improving the frontend in Vitrivr, getting the existing pose data into Cineast, and making the normalisation for literal search in Cineast and the distance measure in Cottontail-DB.

# Front end improvements

The main front end improvement is making sure people can only construct valid queries. This means that given a model for a query like "just the hand", "only the arm and the hand" we should validate the query to make sure the example pose has all the required key points before letting the user make the query.

# HDF5

Getting a working way of reading the HDF5 formatted pose data is important so that the existing OpenPose data can be used with Cineast, and that so the pose extraction can be run independently of Cineast in case it's needed by other Red Hen projects. (Also this is currently the only way to use a GPU.) Unfortunately, getting a working HDF5 reading library took some time -- which I didn't really expect since it's such a popular format. Here's what I tried:

 * First I tried https://github.com/jamesmudd/jhdf which is a pure Java implementation of HDF5. Unfortunately it does not support slicing, which means that there is no way to load just part of a pose at a time. This means that it can only load all the poses in an entire video at a time, which uses too much memory.
 * Next I looked at using the official HDF5 Java libraries. Unfortunately, they are not available in any repository from which they can be fetched with Gradle. Every other dependency of Cineast is managed this way, so it seems new dependencies should be too. I found a message on the HDF5 group mailing list where they had been asked about it, and had replied, so clearly they are aware of the issue, but have not done anything to meet the expectations of contemporary Java users.
 * Next I tried to use the JavaCPP preset for HDF5. This made sense since I was already using a JavaCPP preset for OpenPose, however I didn't manage to get the memory management right, after spending quite a while trying. After a bit too much time-sinked into this, I gave up and spent some time looking extra hard for an alternative...
 * Finally, I found that I could use the NetCDF library. Unfortunately I had not found this previously, since I had been searching for HDF5, but NetCDF *is* HDF5 they are essentially the same format. After finding this library, everything else dropped into place pretty quickly.

# Working with Cineast segments

Whether using literal feature-engineered embeddings or semantic embeddings trained using metric learning, we must find some way to associate these representations with actual parts of a video which Cineast understands. It seems that currently Cineast only really deals with one segmentation of any particular file.

As a side node, it seems like it would be a good roadmap item for Cineast to support multiple segmentations per file. We might like to have gestures have one segmentation and have scene based segmentations, fixed interval based segmentations, segmentations based on subtitles queues, per frame information, per video information, segmentations based on the advert/studio/out of studio information available in some of the Red Hen data and so on. Additionally we might like to constraint some segmentations to be nested while allowing others to overlap.

Within the current approach, I decided to create a Cineast importer that would assume some segments are already available in the database. Note that this is a different approach to the existing importers, which are mainly for importing test sets for shared tasks/competitions, including externally defined data. The importer associates all pose data from each frame with the segment within which the pose appears. Typically, Cineast segments are no longer than 30 seconds and do no span scenes, so this should at least give results somewhere near to a hit -- but clearly this could be improved. Perhaps the importer could as well have been an extractor, since these are already supposed to associate their outputs with existing segments, but in this case there is not currently a good way of pointing Cineast to a file other than the video file and telling Cineast it is somehow associated with it. Perhaps there may be a gap for an abstraction between importers and extractors in Cineast?

# Normalisation and distance measure

The vectors produced by the literal search "just-so-happen" (yes it's also a time saving measure) to be the same as the inputs to the GCN trained with metric learning. These vectors are the flattened 2D keypoints [x1, y1, x2, y2...]. These are min-max scaled (without regards to aspect ratio) to normalise them.

Next the distance measure is defined. It's the sum of the Euclidian distances between keypoints. While I have added this measure to Cottontail, I'm not 100% how it operates. It looks like the Locality Sensitive Hashing (LSH) only works for cosine distance. While it would probably be possible to create an special LSH for this distance measure, for the purposes of simplicity hopefully it's possible somehow to search using the cosine LSH index and rerank with this custom distance.

# Next steps

Next I will set up a test instance only on the Ellen DeGeneres data, and use this to make some kind of simple evaluation of the literal search. Next I will return to complete the metric learning. After this I will address some current shortcomings:

 * Should be able to select from multiple poses. I see this mainly being useful when uploading an image (already supported) rather than using the webcam.
 * Need to integrate some pretrained hand detector at query time in case not enough other body parts are visible to capture the wrists and therefore the hands.
 * Next to both query selection, indexing and allow querying from mirrored versions in a user friend manner.

Another wishlist item which I don't think I'll be able to handle before the summer's end:
 * Actually highlight the found pose information within the result. The reason is that this would require quite a bit of extra work in Cineast (I think).