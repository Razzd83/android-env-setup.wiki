## HTC Desire510 EU 64bit version numbers (unmodified factory)

    Android             v4.4.3    (API lvl 19)
    Bootloader          3.19.0.0000
    HTC Sense           v6.0
    Softwarenummer      1.51.401.2
    HTC SDK API-niveau  6.25
    Kernel-versie    3.10.28-g930be6d
                     and@AABM #1
                     SMP PREEMPT
    Smalbandversie   01.02.012_U10251_39.08.40922_F
    Build nummer     1.51.401.2.CL407309 release-keys
    CW               KTU84L release-keys
    CW               A11 VF/263881
    Board            msm8916
    Hardware         qcom
    Java VM          Dalvik 1.6.0
    Kernel Arch      armv7l
    CPU              Qualcomm Snapdragon 400/410 1,19GHz
    Cores            4
    Architecture     4x ARM Cortex-A53 @ 1.19GHz
                     Qualcomm Krait  ARMv7-A
    Revision         r0p0
    GPU Vendor       Qualcomm
    GPU renderer     Andreno 306 @ 400MHz

## Build versioning explained

`http://source.android.com/source/build-numbers.html`

Starting with Cupcake, individual builds are identified with a short build code, e.g. FRF85B.

The first letter is the code name of the release family, e.g. F is Froyo.

The second letter is a branch code that allows Google to identify the exact code branch that the build was made from, and R is by convention the primary release branch.

The next letter and two digits are a date code. The letter counts quarters, with A being Q1 2009. Therefore, F is Q2 2010. The two digits count days within the quarter, so F85 is June 24 2010.

Finally, the last letter identifies individual versions related to the same date code, sequentially starting with A; A is actually implicit and usually omitted for brevity.

The date code is not guaranteed to be the exact date at which a build was made, and it is common that minor variations added to an existing build re-use the same date code as that existing build.

## Android sources dev environment download and installation using Gentoo.


### ## Cross compiler sources used to build for arm chips
https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.7 -b android-4.4.3_r1

