# References
## Cpp setups for Opencv + Tensorflow
* https://jacobgil.github.io/deeplearning/tensorflow-cpp 
## Related Isseues
* Running inference with TensorRT optimized protobuf using C++ API
  * https://github.com/tensorflow/tensorflow/issues/22005

# Manual
* Source setup 
```sh
$ cd tensorflow/tensorflow/cc
$ git clone https://github.com/stereoboy/tf_cpp_tutorials.git
```
* Build
```sh
$ bazel run --config=opt --config=cuda //tensorflow/cc/tf_cpp_tutorials/cv_camera:viewer
Starting local Bazel server and connecting to it...
WARNING: The following configs were expanded more than once: [cuda]. For repeatable flags, repeats are counted twice and may lead to unexpected behavior.
INFO: Invocation ID: 90c81be1-3029-4351-b93f-7a19248f0e03
INFO: Analysed target //tensorflow/cc/tf_cpp_tutorials/cv_camera:viewer (107 packages loaded, 8794 targets configured).
INFO: Found 1 target...
Target //tensorflow/cc/tf_cpp_tutorials/cv_camera:viewer up-to-date:
  bazel-bin/tensorflow/cc/tf_cpp_tutorials/cv_camera/viewer
INFO: Elapsed time: 24.385s, Critical Path: 13.53s
INFO: 2 processes: 2 local.
INFO: Build completed successfully, 7 total actions
INFO: Build completed successfully, 7 total actions
```