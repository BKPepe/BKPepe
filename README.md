# Josef Schlehofer 👋

**Linux Kernel & Embedded Systems Developer**<br>
*Bootloaders · Networking · Wireless Drivers · Open Source*

Former Turris OS developer, contributing to the Linux kernel, U-Boot, OpenWrt and Armbian. I focus on hardware enablement, networking drivers and embedded systems.

## 🐧 Linux Kernel

I [restored 6 GHz access point support](https://github.com/torvalds/linux/commit/b866fd20c9077c979a6269594f9cf7f77df09119) in the Realtek `rtw89` driver, [backported the changes to OpenWrt](https://github.com/openwrt/openwrt/commit/6ce820d02b36945219d8b6fa35b125b67e2d77d9) and tested them on a Turris Omnia with a Cudy BE6500 USB adapter.

- **Wi-Fi and Ethernet** · I added [status LED support for MT7925 USB adapters](https://github.com/torvalds/linux/commit/79afd76dc3d7beb33cdd94b75d8491a5f37ab05e) such as the NETGEAR A9000 and fixed [transmit rate limits in Marvell's `mvneta` driver](https://github.com/torvalds/linux/commit/96ef1ae9e1deb8ff48bc37b224696bd42a653625) so they survive interface restarts and MTU changes.
- **Board support** · I added the [ODROID-U2 device tree](https://github.com/torvalds/linux/commit/a312b2f6ce258fce3d8e89b939227932380b6017) and fixed [WAN link recovery on Turris 1.x](https://github.com/torvalds/linux/commit/4db0ccf57cab7e34694d26a346c5793a7586a1b1).
- **Storage and I²C** · I fixed [asynchronous write handling in `dm-crypt`](https://github.com/torvalds/linux/commit/6fed9e26810f0b466dbcebe35a73d1fd48793ff5) and [bus speed detection behind I²C multiplexers](https://github.com/torvalds/linux/commit/73dac2363489abce7271a358ba967b5c2acc1fe2) in the Atmel driver.

[My mainline commits on kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=josef.schlehofer)

## 🔧 U-Boot

On Turris 1.x, I tracked down why U-Boot sometimes [couldn't find the device tree on PowerPC](https://github.com/u-boot/u-boot/commit/b9cefbcab172d735d53d82e36b8b26d76a77f12e) and [restored SPD reads over legacy I²C during memory initialization](https://github.com/u-boot/u-boot/commit/0384dd3d2ec30d910b6138b78fc0f41950b1b52c).

I also fixed [image size issues with link-time optimization](https://github.com/u-boot/u-boot/commit/343472c493b0d2b6177d469dce12ca451c0da352) and made it possible to [build `kwboot` on macOS](https://github.com/u-boot/u-boot/commit/af5ea6f9b0cff8720eff993adc2ff445fc0ef8ac).

## 📡 OpenWrt & Armbian

- **OpenWrt** · I maintain packages such as [`librespeed-cli`](https://github.com/openwrt/packages/commit/3cc304a78e076ca6e09805f707096f0ddc6c9112), backport driver fixes and work on [LuCI](https://github.com/openwrt/luci/pull/9484) and [CI checks](https://github.com/openwrt/openwrt-bot-worker/pull/150). I've also addressed a [boot hang on PowerPC](https://github.com/openwrt/openwrt/commit/524fafc43ac83627cb069c680c0c6815b664f71d) and a [LuaJIT build failure on RISC-V](https://github.com/openwrt/packages/commit/7b278a1a9e81cf8b5967b363e5befb0357024011).
- **Armbian** · I added support for the [Turris Omnia](https://github.com/armbian/build/commit/5a14de44027be4e33255b850ef69a7032bef376e) and the [ODROID-U2, U3 and X2](https://github.com/armbian/build/commit/5d0679d30533efdd32f421aaad2a98363cb9733d). On the Omnia, you can install Armbian using the router's built-in rescue system.

## 🌍 Other Open Source Contributions

- **LibreSpeed** · I work on the [Go](https://github.com/librespeed/speedtest-cli/pull/164) and [Rust](https://github.com/librespeed/speedtest-cli-rust/pull/57) command-line clients and [rewrote the Android UI with Jetpack Compose](https://github.com/librespeed/speedtest-android/pull/49).
- **Tvheadend** · I improve [web accessibility](https://github.com/tvheadend/tvheadend/pull/2462) and keep the [programme guide in sync with recording and channel changes](https://github.com/tvheadend/tvheadend/pull/2488).
- **Build systems and portability** · I've contributed fixes to [LLVM](https://github.com/llvm/llvm-project/pull/247324), [CPython](https://github.com/python/cpython/pull/164257), [Netdata](https://github.com/netdata/netdata/pull/24794), [btrfs-progs](https://github.com/kdave/btrfs-progs/pull/1246) and [syslog-ng](https://github.com/syslog-ng/syslog-ng/pull/5856).
- **Localization** · I translate [MyBB into Czech](https://github.com/BKPepe/MyBB_CZE-translation-1.8.x).

[Browse my merged pull requests on GitHub](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3ABKPepe&type=pullrequests)

## 🛠 Technologies

<p> <img alt="C, Linux, Bash, Go, Rust, Kotlin, Git and GitHub Actions" src="https://skillicons.dev/icons?i=c,linux,bash,go,rust,kotlin,git,githubactions" /> </p>

## 📊 GitHub Statistics

<p align="center">
  <img alt="GitHub statistics for BKPepe" src="https://github-stats-extended.vercel.app/api?username=BKPepe&show=reviews,discussions_started,discussions_answered,prs_merged,prs_merged_percentage,prs_commented,prs_reviewed,issues_commented&show_icons=true&include_all_commits=true&theme=default_repocard" />
</p>
