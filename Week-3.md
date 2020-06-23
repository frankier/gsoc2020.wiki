## Running a SnakeMake pipeline on the cluster

SnakeMake boasts support for running pipelines using various cluster management software, however this functionality is in flux. In particular, one thing that might be needed is to configure particular resources required per task. It might be nice to separate this detail from the overall structure of the pipeline. The old way of doing this was cluster configuration https://snakemake.readthedocs.io/en/stable/snakefiles/configuration.html#cluster-configuration-deprecated . The new way is to use configuration profiles which take care of the specifics of different cluster environments.

I wrote some bash and modified forked the SLURM configuration profile https://github.com/Snakemake-Profiles/slurm so that everything can run within the Singularity container. Normally, Snakemake assumes you have an uncontainerised Snakefile running on a login node, and that each stage may have its own container -- however in this case one container for the whole pipeline seems appropriate. I started by trying to bind in the SLURM utilties like `sbatch`, but gave up when I realised this would required binding lots of libraries include LDAP/NSS. Instead, the profile communicates with a bash script running on the host, making requests through a names pipe and getting responses back in files on the file system. This isn't ideal, but seems to be reasonable reliable so far. This way we get everything mostly containerised -- all we need is a 100 line bash script on the host -- and can import anything we like in the Snakefile.

After doing this, I was able to run my Snakemake pipeline, which currently just runs OpenPose on the training data.

## Binding OpenPose with JavaCPP

I spent some time wrapping OpenPose with JavaCPP. The main information I used to do this was https://github.com/bytedeco/javacpp/wiki/Mapping-Recipes#specifying-names-to-use-in-java and the JavaDoc http://bytedeco.org/javacpp/apidocs/ . Neither went into quite enough detail, so referring to the existing mappings JavaCPP presets was needed.

The resulting package can be be fetched with normal Java dependency management tools and will manage the native libraries for OpenPose as well as its dependencies: Caffe & OpenCV.

The pull request is here: https://github.com/bytedeco/javacpp-presets/pull/898

## Results of conversion job

* 76 files had unrecoverable errors and produced unreadable output
* 34472 produce readable -- at least partial output 
  * Of which 951 have an error -- usually missing frames or frames completely out of order -- but only very near the end, and thus should only be slightly truncated
  * Of which 2 seem mostly fine, but may also be missing frames

Less than 3% of the data has any kind of problem, so I will consider this sufficient for the pilot data.

## Next steps

Next I will focus on visualising the manual embedding to understand the hand data and making the pose embeddings as well as improving the tracking code and running it on the 2017 and DeGeneres data.