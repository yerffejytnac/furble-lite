### Context

Starting from the git sha `37544c7e0ca30b946e53b83f46594736e88ffc02` to newer on the `vTEST-245f` branch, the `furble` repository has added support for the M5StickS3, which enables compatibility for the target device, and reference for the work we will be focusing on.

We are also ONLY concerned with camera support for Fujifilm cameras.

### Goals

Create a lightweight, performance optimized version of `furble` for the M5StickS3 device, and only for use with Fujifilm camera control over BLE that will live in the `m5sticks3-ble` repo, and can be compiled and deployed as its own, separate project.

Implement a slimmed down version only for the M5StickS3 **without removing any necessary code to compile/install on a real device**.
