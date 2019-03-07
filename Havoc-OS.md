**shell**
```shell
. build/envsetup.sh

# bionic
pushd bionic
git fetch https://github.com/Havoc-OS/android_bionic.git pie
# f36824e (might cause regressions)
# bf4c138 (The per-process API level override will take care of this) # 7a3d38b
git revert f36824e bf4c138

popd
```