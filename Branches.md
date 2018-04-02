There are three currently maintained branches that match our compilation script: _lambda-reborn_, _nougat-mr2_ and _lineage-15.1_. All others are peripherical branches with a mix of fixes, features, and obsession.

**[lambda-reborn](https://github.com/GalaticStryder/android_kernel_leeco_msm8996/tree/lambda-reborn)**

This branch is specially designed as an OEM Kernel replacement - you read it correctly - we're replacing the OEM role here and pushing the moribund OEM Kernel to its funeral since they don't push updates of any nature anymore.

**[nougat-mr2](https://github.com/GalaticStryder/android_kernel_leeco_msm8996/tree/nougat-mr2)**

This branch was used on AOSPA (Paranoid Android) 7.x for the Le Pro3 and only supports that device, it has reach EOL as of now and shall not receive any updates whatsoever.

**[lineage-15.1](https://github.com/GalaticStryder/android_kernel_leeco_msm8996/tree/lineage-15.1)**

This branch is now the current mainline branch of all Lambda Kernel development, it's still in early stage but should fill the hiatus from absent OEM releases just fine.

In theory, it should work on LineageOS 14.1 and even AOSPA 7.x due to the LA.UM Kernel base but we are not going to allow that kind of "upgrade" due to the potential incompatibility with userspace in those mentioned versions.