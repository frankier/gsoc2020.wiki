# Week 13

## Pre-embedding hands

Pre-embedding the both hands for every pose of every frame of the 23 video Ellen DeGeneres collection took 2 hours on 4 V100 GPUs. Embedding the a whole year with the same resources would take about 3 weeks. The GPU utilization wasn't always at 100% so it's possible I/O was a bottleneck so there could be room for improvement which would certainly be nice if more pose types were to be embedded.

The importer works similarly to the pose and subtitle importers. I ran into an issue with netCDF-java and so it uses JSON instead (the files are around 4x as big) https://github.com/Unidata/netcdf-java/issues/460

## Orientations

I also worked on mirroring of poses as part of the query search

# Final report

