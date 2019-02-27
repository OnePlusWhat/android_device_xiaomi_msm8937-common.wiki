**local_manifest.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
    <project path="device/xiaomi/msm8937-common" name="nichcream/android_device_xiaomi_msm8937-common" remote="github" revision="lineage-16.0" />
    <project path="device/xiaomi/land" name="nichcream/android_device_xiaomi_land" remote="github" revision="lineage-16.0" />
    <project path="device/xiaomi/santoni" name="nichcream/android_device_xiaomi_santoni" remote="github" revision="lineage-16.0" />
    <project path="kernel/xiaomi/msm8937" name="nichcream/android_kernel_xiaomi_msm8937" remote="github" revision="lineage-16.0" />
    <project path="vendor/xiaomi" name="nichcream/proprietary_vendor_xiaomi" remote="github" revision="lineage-16.0" />
    <project path="packages/resources/devicesettings" name="LineageOS/android_packages_resources_devicesettings" remote="github" revision="lineage-16.0" />
</manifest>
```
----
```shell
. build/envsetup.sh

# bionic
pushd bionic
git fetch https://github.com/LineageOS/android_bionic.git lineage-16.0 --depth=15
git revert 82bcdd6 e4c8e3d # might cause regressions

popd

# lineage-sdk
repopick 241779 # sdk: Change night/day mode transition behavior

# frameworks/av
repopick 241802 # Revert "effects: fix volume burst on pause/resume with AudioFX"
--repopick 242409 # stagefright: add changes related to high-framerates in CameraSource-- (Merged)
```