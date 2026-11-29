# nano — Fully Static Build (8 targets)

**Languages:** [English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

---

## English

A standalone, fully static build of **nano**, a small and friendly text editor. Eight executables are provided — four for Linux (musl) and four for Android (NDK, API 24) — together with the upstream source and build scripts. The binaries have no dynamic interpreter and no shared-library dependencies, and are aligned to 16 KB pages, so they run on Android phones (Android 7–16), embedded devices, and minimal Linux systems.

**Upstream version:** nano 8.7 (ncurses 6.4)

### Executables

| File | Size | MD5 |
|---|---:|---|
| nano-android-arm | 935,476 B | `c5e7105e89e1228c156ecbba0bfef5e3` |
| nano-android-arm64 | 1,146,416 B | `d473a7469d1c2d1a79fc21b89eff0b29` |
| nano-android-x64 | 1,184,416 B | `56cec54c05e815cff8f24b552250fbcd` |
| nano-android-x86 | 1,209,564 B | `2438873034015bbe0b2fad44b34eb04e` |
| nano-linux-arm64 | 750,808 B | `8fdf31a77646fcbb164bb3e248af644f` |
| nano-linux-armhf | 703,188 B | `4526b4219eb64f4a86fce0e94449f216` |
| nano-linux-x64 | 793,688 B | `c96c7bbfbb5d8a31733260cf23333a16` |
| nano-linux-x86 | 731,256 B | `0d64468b8b07e4b78c01e6183e11fdfb` |

### Static verification

```bash
readelf -l <binary> | grep -c INTERP   # 0
readelf -l <binary> | grep LOAD        # align 0x4000 (16 KB)
file <binary>                         # statically linked
```

### Install and run

```bash
# Linux
install -m755 bins/nano-linux-x64 /usr/local/bin/nano
nano

# Android (via adb)
adb push bins/nano-android-arm64 /data/local/tmp/nano
adb shell "chmod 755 /data/local/tmp/nano"
adb shell "/data/local/tmp/nano"
```

### Repository layout

```
bins/     Eight executables (linux & android, x64/x86/arm64/arm)
build/    Build scripts
patches/  Patches
src/      Upstream source
```

### Offline build

The source and build scripts are included for fully offline reproduction. The Linux targets use zig (musl cross-compilation) and the Android targets use the NDK (API 24):

```bash
# Run the bundled build script (see build/)
sh build/build-nano-8.sh
```

| Target | Linux triple | Android triple |
|---|---|---|
| x64 | x86_64-linux-musl | x86_64-linux-android24 |
| x86 | x86-linux-musl | i686-linux-android24 |
| arm64 | aarch64-linux-musl | aarch64-linux-android24 |
| arm | arm-linux-musleabihf | armv7a-linux-androideabi24 |

### License

This project redistributes a static build of **nano** under the **GNU GPL-3.0** license; see [LICENSE](LICENSE) for the full text. The upstream source and copyright belong to the original authors.

The bundled ncurses is licensed under the permissive MIT-style license.

---

## 简体中文

**nano** 的独立全静态构建包，小巧易用的文本编辑器。共提供 8 个可执行文件——Linux（musl）4 个、Android（NDK，API 24）4 个，并附上游源码与构建脚本。可执行文件无动态解释器、无共享库依赖，按 16 KB 页对齐，可在安卓手机（Android 7–16）、嵌入式设备和精简 Linux 系统上运行。

**上游版本：**nano 8.7 (ncurses 6.4)

### 可执行文件

| 文件 | Size | MD5 |
|---|---:|---|
| nano-android-arm | 935,476 B | `c5e7105e89e1228c156ecbba0bfef5e3` |
| nano-android-arm64 | 1,146,416 B | `d473a7469d1c2d1a79fc21b89eff0b29` |
| nano-android-x64 | 1,184,416 B | `56cec54c05e815cff8f24b552250fbcd` |
| nano-android-x86 | 1,209,564 B | `2438873034015bbe0b2fad44b34eb04e` |
| nano-linux-arm64 | 750,808 B | `8fdf31a77646fcbb164bb3e248af644f` |
| nano-linux-armhf | 703,188 B | `4526b4219eb64f4a86fce0e94449f216` |
| nano-linux-x64 | 793,688 B | `c96c7bbfbb5d8a31733260cf23333a16` |
| nano-linux-x86 | 731,256 B | `0d64468b8b07e4b78c01e6183e11fdfb` |

### 静态性核验

```bash
readelf -l <二进制> | grep -c INTERP   # 0
readelf -l <二进制> | grep LOAD        # align 0x4000（16 KB）
file <二进制>                         # statically linked
```

### 安装与运行

```bash
# Linux
install -m755 bins/nano-linux-x64 /usr/local/bin/nano
nano

# Android（通过 adb）
adb push bins/nano-android-arm64 /data/local/tmp/nano
adb shell "chmod 755 /data/local/tmp/nano"
adb shell "/data/local/tmp/nano"
```

### 仓库结构

```
bins/     八个可执行文件（linux 与 android，x64/x86/arm64/arm）
build/    构建脚本
patches/  补丁
src/      上游源码
```

### 离线编译

源码与构建脚本已包含，可完全离线复现。Linux 目标使用 zig（musl 交叉编译），Android 目标使用 NDK（API 24）：

```bash
# 运行附带的构建脚本（见 build/）
sh build/build-nano-8.sh
```

| 目标 | Linux triple | Android triple |
|---|---|---|
| x64 | x86_64-linux-musl | x86_64-linux-android24 |
| x86 | x86-linux-musl | i686-linux-android24 |
| arm64 | aarch64-linux-musl | aarch64-linux-android24 |
| arm | arm-linux-musleabihf | armv7a-linux-androideabi24 |

### 许可证

本项目以 **GNU GPL-3.0** 许可证重新分发 **nano** 的静态构建，完整文本见 [LICENSE](LICENSE)。上游源码与版权归原作者所有。

附带的 ncurses 采用宽松的 MIT 风格许可证。

---

## 繁體中文

**nano** 的獨立全靜態建構包，小巧易學的文字編輯器。共提供 8 個可執行檔——Linux（musl）4 個、Android（NDK，API 24）4 個，並附上游原始碼與建構腳本。可執行檔無動態直譯器、無共用程式庫相依性，按 16 KB 頁對齊，可在安卓手機（Android 7–16）、嵌入式裝置和精簡 Linux 系統上執行。

**上游版本：**nano 8.7 (ncurses 6.4)

### 可執行檔

| 檔案 | Size | MD5 |
|---|---:|---|
| nano-android-arm | 935,476 B | `c5e7105e89e1228c156ecbba0bfef5e3` |
| nano-android-arm64 | 1,146,416 B | `d473a7469d1c2d1a79fc21b89eff0b29` |
| nano-android-x64 | 1,184,416 B | `56cec54c05e815cff8f24b552250fbcd` |
| nano-android-x86 | 1,209,564 B | `2438873034015bbe0b2fad44b34eb04e` |
| nano-linux-arm64 | 750,808 B | `8fdf31a77646fcbb164bb3e248af644f` |
| nano-linux-armhf | 703,188 B | `4526b4219eb64f4a86fce0e94449f216` |
| nano-linux-x64 | 793,688 B | `c96c7bbfbb5d8a31733260cf23333a16` |
| nano-linux-x86 | 731,256 B | `0d64468b8b07e4b78c01e6183e11fdfb` |

### 靜態性核驗

```bash
readelf -l <可執行檔> | grep -c INTERP   # 0
readelf -l <可執行檔> | grep LOAD        # align 0x4000（16 KB）
file <可執行檔>                         # statically linked
```

### 安裝與執行

```bash
# Linux
install -m755 bins/nano-linux-x64 /usr/local/bin/nano
nano

# Android（透過 adb）
adb push bins/nano-android-arm64 /data/local/tmp/nano
adb shell "chmod 755 /data/local/tmp/nano"
adb shell "/data/local/tmp/nano"
```

### 倉庫結構

```
bins/     八個可執行檔（linux 與 android，x64/x86/arm64/arm）
build/    建構腳本
patches/  修補程式
src/      上游原始碼
```

### 離線建構

原始碼與建構腳本已包含，可完全離線重現。Linux 目標使用 zig（musl 交叉編譯），Android 目標使用 NDK（API 24）：

```bash
# 執行附帶的建構腳本（見 build/）
sh build/build-nano-8.sh
```

| 目標 | Linux triple | Android triple |
|---|---|---|
| x64 | x86_64-linux-musl | x86_64-linux-android24 |
| x86 | x86-linux-musl | i686-linux-android24 |
| arm64 | aarch64-linux-musl | aarch64-linux-android24 |
| arm | arm-linux-musleabihf | armv7a-linux-androideabi24 |
### 授權條款

本計畫以 **GNU GPL-3.0** 授權條款重新散佈 **nano** 的靜態建構，完整內容見 [LICENSE](LICENSE)。上游原始碼與版權歸原作者所有。

附帶的 ncurses 採用寬鬆的 MIT 風格授權條款。

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
