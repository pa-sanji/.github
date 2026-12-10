ArcvelleOS Vertex Xtended
Build Date : 10/12/2026
- Renamed build variant to Vertex Xtended (`ArcvelleOS-vertex-Xtended-alioth-*-gapps/vanilla.zip`).
- Updated the kernel to `staging-bpf2` with full history, Android 16+ BPF support, AW8697 haptics, schedutil up/down rate-limit tunables, memcg/PSI, and switched to hookless KernelSU (`re-noroi/KernelSU` `xxksu-driver`).
- Fixed PD/PPS fast charging while cool and restored `thermal_message` `sconfig` support.
- Reduced active battery drain and touch discharge spikes: aligned touch/scroll boosts, schedutil, and SurfaceFlinger timers with AOSP; toned down `kona` QTI launch/animation perf boosts; enabled SurfaceFlinger layer caching and HWUI 70% CPU budget; disabled `logcatd` persistence on `user` builds; reduced `Smart5gService` wakeups and `IServicetracker` binder churn.
- Fixed AOD on charge and enabled `DOZE_SUSPEND` + decoupled auto-suspend so the AP can sleep during AOD, with burn-in protection for status bar and navbar.
- Added Ambient Display bottom info (battery percentage, battery & CPU temperature, user name) and icon toggle.
- Added Lockscreen charging info toggle and OmniJaws weather in Smartspace (for Vanilla/microG builds).
- Added Alternate QS tile and notification background color toggles (under Display) and fixed heads-up notification blur / off-main-thread detach crashes.
- Added Per-app hybrid rendering (with SystemUI, Launcher, and per-app picker), Floating rotation button toggle, Copy screenshots to clipboard only (with save-to-storage action), Show clipboard overlay toggle, and Ignore wallpaper dimming requests toggle.
- Added Force `LTE_CA` per-subscription override, enabled VoNR by default across carriers, restored Bangladesh (470) and Unifi (502/153) APNs for mobile data, fixed SIM network selection crash, and quieted N1 mode query log spam.
- Fixed YouTube HDR border flashing and unlocked native Enhanced HDR brightness settings via `alioth` display configuration and HDR/WCG composition properties.
- Upgraded the status bar real-time network speed indicator to AxionAOSP's compact stacked layout.
- Enabled Laminar PowerHAL uclamp.min ADPF boosting via SELinux policy and silenced SDM hardware scaler log spam.
- Improved Wi-Fi roaming and network switching by aligning `alioth` Wi-Fi overlays, country code, and roaming config.
- Fixed NFC support on `alioth` CLO trees.
- Included Aperture camera only on Vanilla/microG builds for QR code scanning while keeping MiuiCamera and Google WebView on GApps builds.
- Updated XiaomiParts with dynamic refresh rate cycling + live QS tile icon, Charging speed limiter profiles, and Qualcomm VPP Picture Engine (SDR-to-HDR and MEMC), while keeping our Material 3 Expressive Compose UI.
- Fixed Launcher3 hotseat pill collapse and blur disappearance when QSB is disabled or after opening apps from folders, merged upstream Launcher3 updates, fixed recents action button alignment/styling, and added an **Use AOSPA themed icons** toggle in Launcher settings.
