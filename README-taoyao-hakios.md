# HakiOS 27.2 GSI — Xiaomi 12 Lite (taoyao)

This branch keeps the HakiOS GSI experiment separate from the iDroid integration work.

## Build inputs

- HakiOS GSI build system: `oosexgang/hxnu-mainline-kernel`, branch `gsi`.
- XNU GSI kernel source: the same upstream repository, branch `common`.
- Android host-kernel candidate: `Meddax/taoyao-kernel-6.12`, branch `linux-6.12`.
- Target: Xiaomi 12 Lite, codename `taoyao`, Qualcomm SM7325 / Snapdragon 778G / Adreno 642L.
- HakiOS GPU mode: `GSI_GPU=arcturus`. Upstream documents Arcturus support for the Adreno A635 family, including Snapdragon 778G.
- Android GSI base: a user-provided AOSP/LineageOS arm64 `system.img` or ZIP, matching the taoyao vendor Android release or newer, with a license that permits modification and distribution of the resulting image.
- iOS payload mode: `GSI_IOS=phone`. The image contains the setup recipe, not Apple's proprietary iOS system image; the phone fetches the IPSW from Apple's server on first boot.

## Important architecture distinction

The HakiOS GSI does **not** contain or boot the Linux 6.12 kernel. XNU runs as a process on the Android/Linux kernel already installed on the phone. The Meddax 6.12 kernel is therefore built as a separate, optional host-kernel candidate. The DSU GSI can be tested on the phone's existing Android kernel first.

The 6.12 workflow produces a separate AnyKernel3 test package with the taoyao DTB/DTBO and modules. It is an experimental kernel artifact, not part of `system.img`; do not flash it until its compatibility with the installed vendor partition and module ABI has been verified.

## GitHub Actions

### 1. Build the taoyao Linux 6.12 kernel

Workflow: **Build taoyao Linux 6.12 host kernel**.

It checks out Meddax's `linux-6.12` branch and follows that repository's clean (`none`) KernelSU build profile. It uploads a flashable AnyKernel3 archive and diagnostic files. This does not modify the phone.

### 2. Build HakiOS 27.2 DSU GSI

Workflow: **Build HakiOS 27.2 GSI for taoyao**.

This workflow is manual because the build downloads Google's Android GSI base and Apple's IPSW. Before running it, provide the direct URL and SHA-256 of an AOSP/LineageOS base whose license permits modification and distribution, and confirm that right in the workflow input. The workflow rejects Google's prebuilt GSI download domains: Google's GSI binary terms restrict modification and derivative redistribution. Also confirm your right to use the Apple IPSW fetched from Apple's server. The workflow verifies the base SHA-256, builds XNU as a Linux program, builds the HakiOS Android host and Arcturus layers, builds the phone-download recipe, packages the DSU image, and runs the upstream image verification.

The expected output is `system.img.xz` plus SHA-256 files in the Actions artifact `HakiOS-27.2-taoyao-DSU-GSI`.

## Installation caution

Use DSU Sideloader, not fastboot flashing. Start with a single/temporary DSU boot where supported and keep the original Android firmware available. HakiOS is experimental; its published GSI documentation warns that telephony is unavailable, including emergency calling, and that its ADB service is root-enabled. Do not use it as a daily-driver system or store credentials in it.
