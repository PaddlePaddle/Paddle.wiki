# Build PaddlePaddle for iOS

The cross-compiling of iOS requires a MacOS system.

## The Build Environment

Please donwload and install Xcode from App Store on the MacOS system.
After a successful installation, we should be able to run the
following command

```bash
xcodebuild -version
```

## Configure CMake Options

A complete list of CMake options related with iOS is
at
[here](https://github.com/PaddlePaddle/Paddle/blob/develop/cmake/cross_compiling/ios.cmake).

Some of these options are mandetory:

- `CMAKE_SYSTEM_NAME`: The target platform; must be `iOS`.  This
  setting would automatically trigger some more changes, including
  `WITH_C_API=ON`, `WITH_GPU=OFF`, `WITH_AVX=OFF`, `WITH_PYTHON=OFF`,
  `WITH_RDMA=OFF`.
- `WITH_C_API`: If build the inference library; must be `ON`, because
  that is the only way we support inference on iOS.
- `WITH_SWIG_PY`: Must be `OFF` because we don't support that Python
  programs calls into C/C++ programs via SWIG on iOS.

Some optional configurations:

- `IOS_PLATFORM`: could be `OS` or `SIMULATOR`.  The default value is `OS`.
  - `OS`: the build result is supposed to run on an iPhone or an iPad
    with a real ARM CPU.
  - `SIMULATOR`: the build result can run on the x86 simulator
    provided by Xcode.
- `IOS_ARCH`: the value depends on that of `IOS_PLATFORM`:

  | `IOS_PLATFORM` | `IOS_ARCH` |
  |----------------|------------|
  | `OS`           | armv7, armv7s, arm64 |
  | `SIMULATOR`    | i386, x86_64 |


