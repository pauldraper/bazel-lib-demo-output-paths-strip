Run

```sh
(cd consumer; bazel build :dir)
```

```txt
INFO: Analyzed target //:dir (0 packages loaded, 0 targets configured).
ERROR: /Users/paul/Library/Caches/bazel/_bazel_paul/54623728a18d9e12c19d279bcf80fe7f/external/dep+/BUILD.bazel:3:18: Copying files to directory external/dep+/dir failed: (Exit 1): copy_to_directory failed: error executing CopyToDirectory command (from copy_to_directory rule target @@dep+//:dir) external/bazel_lib++toolchains+copy_to_directory_darwin_arm64/copy_to_directory bazel-out/cfg/bin/external/dep+/dir_config.json dep+

Use --sandbox_debug to see verbose messages from the sandbox and retain the sandbox build root for debugging
2026/03/03 13:29:36 failed to lstat file bazel-out/darwin_arm64-fastbuild/bin/external/dep+/example/file: lstat bazel-out/darwin_arm64-fastbuild/bin/external/dep+/example/file: no such file or directory
Target @@dep+//:dir failed to build
Use --verbose_failures to see the command lines of failed build steps.
INFO: Elapsed time: 0.195s, Critical Path: 0.03s
INFO: 2 processes: 2 internal.
ERROR: Build did NOT complete successfully
```
