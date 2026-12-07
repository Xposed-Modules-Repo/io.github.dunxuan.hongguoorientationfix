# 红果要翻转 · HONGGUO Flip

让**红果免费短剧**（`com.phoenix.read`）横屏播放时随设备方向**自由左右翻转**——
即使系统"自动旋转"处于锁定状态也能翻。

**Scope**: `com.phoenix.read` ｜ **API**: libxposed 101 / 102（实测 LSPosed 2.2.1 / 2.2.2，API 102）
**版本**：2.0.0（versionCode 12）｜ **诊断日志 tag**：`HongguoFlip`

## 问题

横屏看剧时画面永远停在进入时的方向，转动设备毫无反应。

真机三组对照实验（Redmi Note 12 Turbo / Android 15，`USER_ROTATION_LOCKED`，自动旋转关闭）：

| 方向值 | 锁定态能否左右翻 |
|---|---|
| `11` USER_LANDSCAPE（红果 manifest 原值） | ❌ 不转 |
| `6` SENSOR_LANDSCAPE | ✅ 能转 |
| `0` / `8` 固定方向 | ✅ 能转 |

**根因**：红果横屏页 `ShortSeriesLandActivity` 声明 `android:screenOrientation="userLandscape"`（`11`）。
`USER_*` 家族在旋转锁定时被系统按 `userRotation` 锁死、不启用传感器；
而 `SENSOR_LANDSCAPE(6)` **不受此限制**，系统会正常响应。

抖音 `LandscapeFeedActivity` 的 manifest 正是 `sensorLandscape(6)`，所以它在锁定态下能正常左右翻。

## 修复（零副作用，不改任何系统设置）

模块只做两件事：

1. `ShortSeriesLandActivity.onCreate` 下发一次 `SENSOR_LANDSCAPE(6)`
   （manifest 的 `11` 由框架直接套用，不经过 `setRequestedOrientation`，hook 拦不到，必须显式覆盖）；
2. hook `Activity.setRequestedOrientation`：横屏页的 `0`/`8`/`11` 一律归一到 `6`
   （防止播放器 SDK 把方向钉死在某一侧），其它页面的固定横屏 `0`/`8` 也改写成 `6`。

旋转判定与执行**全部交给系统** —— 与抖音同一条路径，因此旋转动画与手感一致，且没有 App 层注入带来的额外延迟。

不注册传感器、不写任何系统设置、不影响其他 App。

## 使用

> 模块**无界面**：没有启动 Activity、没有桌面图标，安装后仅在 LSPosed 模块列表中显示。

1. 安装 APK，在 LSPosed 中启用「红果要翻转」（作用域默认已含 `com.phoenix.read`）
2. 强行停止红果免费短剧（或重启手机）
3. 进入短剧横屏全屏，左右转动设备即可翻转

验证：

```
adb logcat -s HongguoFlip
```

预期看到：

```
land hook OK: onCreate
land onCreate: 11 -> SENSOR_LANDSCAPE(6) @ ShortSeriesLandActivity
setRequestedOrientation(0) @...ShortSeriesLandActivity [land] -> SENSOR_LANDSCAPE(6)
```

排障：

- 日志完全空白 → 模块未加载：检查 LSPosed 版本（≥API 101）、模块启用、作用域、强停应用
- 有 `land hook OK` 但无 `land onCreate` → 未进入横屏页（确认点了全屏按钮）

## 机型兼容性

`6` 在锁定态可转这一结论**只在一台机器上验证**：

| 机型 | 系统 | 结果 |
|---|---|---|
| Redmi Note 12 Turbo `23049RAD8C` | MIUI/HyperOS `AQ3A.250226.002`（Android 15） | ✅ 能翻 |

AOSP 语义上 `SENSOR_LANDSCAPE` 属于 sensor 家族，理应不受 `USER_ROTATION_LOCKED` 限制；
但各家 ROM 的 `WindowManager` / `DisplayRotation` 实现存在差异，不排除部分机型仍不翻。

**若你的机型不翻**，请附机型、系统版本、`adb logcat -s HongguoFlip` 输出开 issue。

## 已知限制

翻转瞬间画面会顿一下（约 200~300ms），这是系统 180° 显示旋转动画（SurfaceFlinger 层）。
"模块注入固定方向"与"纯系统旋转"两条路径实测卡顿一致，与本模块实现无关，抖音同样存在。

## 构建与源码

源码仓库（基于 [libxposed/example](https://github.com/libxposed/example) 模板）：
https://github.com/dunxuan/io.github.dunxuan.hongguoorientationfix

```powershell
cd module-project
./gradlew assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

Release tag 格式：`versionCode-versionName`（当前 `12-2.0.0`）。

## License

Apache-2.0
