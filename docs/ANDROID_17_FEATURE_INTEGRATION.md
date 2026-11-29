# Android 17 feature integration

## Upstream MistOS

Use the current Mistify and SystemUI QS selector: Settings.Secure.ax_qs_style (0 = stock Android, 1 = MistOS). The previous local Settings.System.mist_qs_style implementation is superseded. Keep upstream landscape controls and customization. Retain the media host and transient popup guards in the companion framework merge.

Use upstream Pocket Mode (Settings.System.pocket_judge, config_pocketModeSupported and PocketService). Do not duplicate its preference. Use upstream cellular RAT/IMS/VoLTE indicators rather than the previous local implementations.

Use the upstream lock screen quick affordances controller and the MistOS SettingsMist product RRO, which selects com.android.wallpaper through config_wallpaper_picker_package. Verify the active overlay and the installed WallpaperPicker2 activity on device. Wallpaper application on the first attempt still requires runtime validation.

## Retained local features

- Storage Refresh: manual vold GC/TRIM maintenance with real completion callbacks, cooldown and success history. Requires the companion LF52406 frameworks_base_qpr2 merge providing IStorageManager.runIdleMaintenanceWithCallback. This is not file defragmentation.
- Security patch date: retain upstream Expressive card design and allow localized security captions and month/year text to wrap. Check large font sizes on device.
- Per-game network latency remains in XiaomiParts and RMNET in the device/kernel repositories, independent of this Settings fork.

The LMOFreeform adaptive floating-window fork remains a separate project.
