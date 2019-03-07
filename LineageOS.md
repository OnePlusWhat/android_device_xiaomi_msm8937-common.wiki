**shell**
```shell
. build/envsetup.sh

# bionic
pushd bionic
git fetch https://github.com/LineageOS/android_bionic.git lineage-16.0
# 82bcdd6 e4c8e3d (might cause regressions)
git revert 82bcdd6 e4c8e3d

popd

# lineage-sdk
# sdk: Change night/day mode transition behavior
repopick 241779

# frameworks/av
# effects: Initialize volume at -96
repopick 242705
# Revert "effects: fix volume burst on pause/resume with AudioFX" (Abandoned)
repopick 241802
# stagefright: add changes related to high-framerates in CameraSource (Merged)
repopick 242409
```