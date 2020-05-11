# OpenPose Singularity container

Before anything else, we need a working Singularity container.

[Peter Uhrig has documented his progress towards a container containing NVCaffe_GPU, Caffe_GPU and Caffe_CPU](http://peter-uhrig.de/openpose-with-nvcaffe-in-a-singularity-container-with-support-for-multiple-architectures/). This seemed like a good starting point to base my work on and so the starting point was copypasted from that post.

First I changed the base image to use a newer version  (the last according to the release notes) based on Python 3 which I will be using later.

    From: nvcr.io/nvidia/caffe:20.03-py3

The rest of this post details specific problems fixed in Singularity definition file.

## Building against CUDA toolkit based on Singularity definition file

The biggest problem to address is the dependency of the build on CUDA from the host system. First thing to understand is what's the relationship between the Nvidia drivers and CUDA toolkit and Docker (reminder: we're working from a Docker base image) and Singularity. There's some good background info in these articles:

* https://medium.com/@lpryszcz/containers-with-cuda-support-5467f393649f
* http://gpucomputing.shef.ac.uk/education/creating_gpu_singularity/ (this describes how to do something like `--nv` before `--nv` existed)

To summarise: in Docker (with nvidia-docker), CUDA-toolkit is installed inside your container, but the host GPU-drivers are used -- whereas in Singularity (with the `--nv` flag) uses both the host CUDA-toolkit. Usually the Docker way produces is largely compatible with singularity since the container's CUDA-toolkit gets overridden by `--nv`.

So where exactly does the OpenPose build fail? Let's take a look at the relevant part of the output:

```
[ 86%] Linking CXX executable 17_synchronous_custom_output.bin`
`/usr/bin/ld: warning: libnvidia-ml.so.1, needed by /usr/local/lib/libcaffe-nv.so, not found (try using -rpath or -rpath-link)`
`/usr/local/lib/libcaffe-nv.so: undefined reference to `nvmlDeviceSetCpuAffinity'`
`/usr/local/lib/libcaffe-nv.so: undefined reference to `nvmlInit_v2'`
`/usr/local/lib/libcaffe-nv.so: undefined reference to `nvmlDeviceGetHandleByPciBusId_v2'`
`/usr/local/lib/libcaffe-nv.so: undefined reference to `nvmlShutdown'
```

`libnvidia-ml.so` is part of the NVIDIA Management Library (NVML) which is part of the Nvidia driver. My understanding is the problem is that symbols from the Nvidia driver aren't available at Singularity build time. There is no `--nv` flag for building a Singularity container, and . However, we don't need them at compile time anyway, as long as they get picked up a run time, so we just need to silence the linker. [This issue comment summarises the main options](https://github.com/NVIDIA/nvidia-docker/issues/775#issuecomment-400178344). In 1) we link just run `-lcuda` to link against against CUDA, which presumably includes stub definitions for symbols from the Nvidia driver, but this might also link with extra stuff we don't need. In 2) we silence the linker and just say all missing symbols are okay, which seems fine, but not quite as good as 3) where we give the linker access to stub .so files with just the symbols from the missing Nvidia driver (the r in rlink means relative, which should avoid us ending up with absolute paths to the stubs in our executable --- good since we want the symbols from the actual driver at runtime).

So the final magic words to add to all cmake command lines compiling GPU versions of OpenPose is:

    -DCMAKE_EXE_LINKER_FLAGS="-Wl,-rpath-link=/usr/local/cuda/lib64/stubs"

But this isn't quite enough. That directory only contains unversioned .so files, but NvCaffe has been linked against a versioned one (I would guess that this is because it's probably been compiled using actual driver rather than stubs). We can just make a symbolic link:

    ln -s /usr/local/cuda/lib64/stubs/libnvidia-ml.so /usr/local/cuda/lib64/stubs/libnvidia-ml.so.1

It's worth pausing for a moment to consider why this problem isn't more frequent for Singularity users in particular. After all, presumably more than a few are trying to make use of CUDA in their research. I propose that it is because of a mix of two factors:
* Frequently most actual build steps are performed in a base Docker image which can be created by someone else either without host drivers by using the stubs outlined here method OR by using host machine's drivers through nvidia-docker (roughly equivalent to `--nv` at build time).
* Or else people might build e.g. a Python extension as part of their Singularity container set up, but in this case the problem won't occur! The linker only complains about missing symbols when executables are made, not when `.so` files, such as Python extensions are built. From [the `ld` man page](https://linux.die.net/man/1/ld): "The default behaviour is to report errors for any undefined symbols referenced in shared libraries if the linker is being used to create an executable, but to allow them if the linker is being used to create a shared library."

## Changes in OpenPose flag behaviour

There have been some changes in the CMake flags OpenPose needs to run correctly. [See this issue/comment](https://github.com/CMU-Perceptual-Computing-Lab/openpose/issues/1575#issuecomment-626302807).

## Speeding up the build

Building OpenCV and CMake takes a significant amount of time. Ideally we could get the build time under 2 hours and could then make use of [Singularity Hub](https://singularity-hub.org/) which has the advantages that:
1. It allows people without Singularity installed to update the container
2. It is an extra layer of protection against the "works on my machine" problem which gives us better reproducibility
3. Free computing/hosting resources

It turns out that the new NVCaffe base does have all the OpenCV headers installed, so we can easily just not build OpenCV.

For CMake, we can get the newer version needed by OpenPose by [adding an extra apt repository](https://blog.kitware.com/ubuntu-cmake-repository-now-available/).

## Fixing errors in included version of Caffe

There is an error in the build of Caffe, resulting from a warning. One way is to patch this version of Caffe, however the underlying reason is the `-Werror` flag. As explained in [this article](https://embeddedartistry.com/blog/2017/05/22/werror-is-not-your-friend/), normally C/C++ compilers maintain a reasonable level of backwards compatibility, but new version can easily introduce new warnings, so `-Werror` should only ever be used in development so as to avoid introducing a dependency on a particular compiler version. The ideal solution therefore is to turn off `-Werror`, so that we have a better chance of building with future compiler versions if need be. This is done by patching the CMakeLists.txt file to pass different options when building Caffe. Ideally we would pass `-DCMAKE_CXX_FLAGS="-Wno-error"`, however this flag would then be inserted before `-Werror`, so the best that can be done is disabling warnings altogether with `-w`.

## Python & making the container a good base

This container is just a base to be extended by the rest of the pipeline in Python. First we need to set `-DBUILD_PYTHON=ON` and then for maximum flexibility, rather than just producing a `%runscript`, we would like to make environment variables available pointing to the correct version of OpenPose `$OPENPOSE` & `$OPENPOSE_BIN` and also adjust the `PYTHONPATH` to point to the correct module. However, there's another hitch: `deviceQuery` doesn't work in this new version of the container, perhaps because unlike `nvidia-smi` it is not bound into the container from the host. However, [nvidia-smi can't give this information](https://stackoverflow.com/questions/40695455/what-utility-binary-can-i-call-to-determine-an-nvidia-gpus-compute-capability). Luckily, it only takes one function call from the CUDA API, so we just include a tiny C++ source file and compile it as part of the container build. A final wrinkle is that the script generated by our `%environment` section runs *before* the host's CUDA toolkit and Nvidia objects are added to the linker path, so we need to add them ourselves. The end result is like so:

```
%post
    # ...

    # Build CUDA capability checker
    g++ /cudacap.cxx -I/usr/local/cuda/include -o /cudacap /usr/local/cuda/lib64/libcudart.so


%environment
    if [ -z "$LD_LIBRARY_PATH" ]; then
        LD_LIBRARY_PATH="/.singularity.d/libs"
    else
        LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/.singularity.d/libs"
    fi

    if nvidia-smi; then
        if [ "$(/cudacap)" -ge "50" ]; then
            echo "#### USING GPU with NVCaffe ####"
            export OPENPOSE_SRC=/opt/openpose
            export OPENPOSE_VAR=gpu
        else
            echo "#### USING Legacy GPU with Custom Caffe ####"
            export OPENPOSE_SRC=/opt/openpose_legacy_gpu
            export OPENPOSE_VAR=legacy_gpu
        fi
    else
        echo "#### USING CPU ####"
        export OPENPOSE_SRC=/opt/openpose_cpu
        export OPENPOSE_VAR=cpu
    fi
    export OPENPOSE=$OPENPOSE_SRC/build
    export OPENPOSE_BIN=$OPENPOSE/examples/openpose/openpose.bin
    export PYTHONPATH="$OPENPOSE/python:$PYTHONPATH"


%runscript
    exec $OPENPOSE_BIN
```

***

***

### Unordered notes

Container environment

```
$ docker inspect -f \
   '{{range $index, $value := .Config.Env}}export {{$value}}{{println}}{{end}}' nvcr.io/nvidia/caffe:20.03-py3


export PATH=/usr/local/mpi/bin:/usr/local/nvidia/bin:/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
export CUDA_VERSION=10.2.89
export CUDA_DRIVER_VERSION=440.33.01
export CUDA_CACHE_DISABLE=1
export _CUDA_COMPAT_PATH=/usr/local/cuda/compat
export ENV=/etc/shinit_v2
export BASH_ENV=/etc/bash.bashrc
export NVIDIA_REQUIRE_CUDA=cuda>=9.0
export NCCL_VERSION=2.5.6
export CUBLAS_VERSION=10.2.2.89
export CUDNN_VERSION=7.6.5.32
export TRT_VERSION=7.0.0.11
export NSIGHT_SYSTEMS_VERSION=2020.1.1
export NSIGHT_COMPUTE_VERSION=2019.5.0.14
export DALI_VERSION=0.18.0
export DALI_BUILD=1062351
export LD_LIBRARY_PATH=/usr/local/cuda/compat/lib:/usr/local/nvidia/lib:/usr/local/nvidia/lib64
export NVIDIA_VISIBLE_DEVICES=all
export NVIDIA_DRIVER_CAPABILITIES=compute,utility,video
export MOFED_VERSION=4.6-1.0.1
export OPENMPI_VERSION=3.1.4
export OMPI_MCA_btl_vader_single_copy_mechanism=none
export LIBRARY_PATH=/usr/local/cuda/lib64/stubs:
export CAFFE_VERSION=0.17.3
export NVIDIA_CAFFE_VERSION=20.03
export PYTHONPATH=:/usr/local/python
export NCCL_P2P_LEVEL=PHB
export NVIDIA_BUILD_ID=11026381
```

OpenCV version in container:
`cat /usr/include/opencv2/core/version.hpp`