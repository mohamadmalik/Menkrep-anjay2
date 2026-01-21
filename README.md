# Menkrep-anjay2
anjay
# This is the main configuration file for Spigot.
# As you can see, there's tons to configure. Some options may impact gameplay, so use
# with caution, and make sure you know what each option does before configuring.
# For a reference for any variable inside this file, check out the Spigot wiki at
# http://www.spigotmc.org/wiki/spigot-configuration/
#
# If you need help with the configuration or have any questions related to Spigot,
# join us at the Discord or drop by our forums and leave a post.
#
# Discord: https://www.spigotmc.org/go/discord
# Forums: http://www.spigotmc.org/

messages:
  whitelist: You are not whitelisted on this server!
  unknown-command: Unknown command. Type "/help" for help.
  server-full: The server is full!
  outdated-client: Outdated client! Please use {0}
  outdated-server: Outdated server! I'm still on {0}
  restart: Server is restarting
advancements:
  disable-saving: false
  disabled:
  - minecraft:story/disabled
settings:
  bungeecord: false
  save-user-cache-on-stop-only: false
  sample-count: 12
  player-shuffle: 0
  user-cache-size: 1000
  moved-wrongly-threshold: 0.0625
  moved-too-quickly-multiplier: 10.0
  timeout-time: 60
  restart-on-crash: true
  restart-script: ./start.sh
  netty-threads: 4
  attribute:
    maxAbsorption:
      max: 2048.0
    maxHealth:
      max: 1024.0
    movementSpeed:
      max: 1024.0
    attackDamage:
      max: 2048.0
  log-villager-deaths: true
  log-named-deaths: true
  debug: false
commands:
  tab-complete: 0
  send-namespaced: true
  log: true
  spam-exclusions:
  - /skill
  silent-commandblock-console: false
  replace-commands:
  - setblock
  - summon
  - testforblock
  - tellraw
world-settings:
  default:
    below-zero-generation-in-existing-chunks: true
    view-distance: default
    simulation-distance: default
    thunder-chance: 100000
    merge-radius:
      item: 0.5
      exp: -1.0
    mob-spawn-range: 8
    item-despawn-rate: 6000
    arrow-despawn-rate: 1200
    trident-despawn-rate: 1200
    zombie-aggressive-towards-villager: true
    nerf-spawner-mobs: false
    enable-zombie-pigmen-portal-spawns: true
    wither-spawn-sound-radius: 0
    end-portal-sound-radius: 0
    hanging-tick-frequency: 100
    unload-frozen-chunks: false
    growth:
      cactus-modifier: 100
      cane-modifier: 100
      melon-modifier: 100
      mushroom-modifier: 100
      pumpkin-modifier: 100
      sapling-modifier: 100
      beetroot-modifier: 100
      carrot-modifier: 100
      potato-modifier: 100
      torchflower-modifier: 100
      wheat-modifier: 100
      netherwart-modifier: 100
      vine-modifier: 100
      cocoa-modifier: 100
      bamboo-modifier: 100
      sweetberry-modifier: 100
      kelp-modifier: 100
      twistingvines-modifier: 100
      weepingvines-modifier: 100
      cavevines-modifier: 100
      glowberry-modifier: 100
      pitcherplant-modifier: 100
    entity-activation-range:
      animals: 32
      monsters: 32
      raiders: 64
      misc: 16
      water: 16
      villagers: 32
      flying-monsters: 32
      wake-up-inactive:
        animals-max-per-tick: 4
        animals-every: 1200
        animals-for: 100
        monsters-max-per-tick: 8
        monsters-every: 400
        monsters-for: 100
        villagers-max-per-tick: 4
        villagers-every: 600
        villagers-for: 100
        flying-monsters-max-per-tick: 8
        flying-monsters-every: 200
        flying-monsters-for: 100
      villagers-work-immunity-after: 100
      villagers-work-immunity-for: 20
      villagers-active-for-panic: true
      tick-inactive-villagers: true
      ignore-spectators: false
    entity-tracking-range:
      players: 128
      animals: 96
      monsters: 96
      misc: 96
      display: 128
      other: 64
    ticks-per:
      hopper-transfer: 8
      hopper-check: 1
    hopper-amount: 1
    hopper-can-load-chunks: false
    dragon-death-sound-radius: 0
    seed-village: 10387312
    seed-desert: 14357617
    seed-igloo: 14357618
    seed-jungle: 14357619
    seed-swamp: 14357620
    seed-monument: 10387313
    seed-shipwreck: 165745295
    seed-ocean: 14357621
    seed-outpost: 165745296
    seed-endcity: 10387313
    seed-slime: 987234911
    seed-nether: 30084232
    seed-mansion: 10387319
    seed-fossil: 14357921
    seed-portal: 34222645
    seed-ancientcity: 20083232
    seed-trailruins: 83469867
    seed-trialchambers: 94251327
    seed-buriedtreasure: 10387320
    seed-mineshaft: default
    seed-stronghold: default
    hunger:
      jump-walk-exhaustion: 0.05
      jump-sprint-exhaustion: 0.2
      combat-exhaustion: 0.1
      regen-exhaustion: 6.0
      swim-multiplier: 0.01
      sprint-multiplier: 0.1
      other-multiplier: 0.0
    max-tnt-per-tick: 100
    max-tick-time:
      tile: 50
      entity: 50
    verbose: false
players:
  disable-saving: false
config-version: 12
stats:
  disable-saving: false
  forced-stats: {}

[{"name":"Malikism","uuid":"3111e11d-a8d8-38cb-91d5-3634898fe22d","expiresOn":"2026-02-18 06:43:53 +0000"},{"name":"fikrahmalas","uuid":"496383ab-814d-3e00-8796-9567464839f5","expiresOn":"2026-02-18 06:08:40 +0000"},{"name":"AbuRazen","uuid":"73445cf6-e61a-3541-9dc5-13755278d088","expiresOn":"2026-02-15 14:17:40 +0000"},{"name":"cheruu","uuid":"bf1ab596-8bb1-39ae-9a05-5eccbecbab9e","expiresOn":"2026-02-15 13:29:24 +0000"},{"name":"Sincron","uuid":"5cb535e5-aeed-3ff5-b150-a6e874e75a63","expiresOn":"2026-02-14 10:25:16 +0000"},{"name":"h3h3h3","uuid":"cd5e8410-c548-30e6-a41c-72219c5d1753","expiresOn":"2026-02-08 12:59:15 +0000"},{"name":"arushiko","uuid":"1f5d7f1b-d06d-3b28-8f11-025f413cfd35","expiresOn":"2026-01-31 02:57:42 +0000"},{"name":"ValenOG","uuid":"a5a92dda-205c-3eef-886e-2df3b2c4588a","expiresOn":"2026-01-29 16:49:46 +0000"},{"name":"Sins","uuid":"736c3f9e-f1d3-35ca-a75f-19cb633b1079","expiresOn":"2026-01-29 12:07:15 +0000"},{"name":"cheru","uuid":"6e307565-042e-39e9-8d88-246e9a9e62e3","expiresOn":"2026-01-27 06:21:34 +0000"},{"name":"cherushia","uuid":"2aaa5bef-a783-3f90-bb6a-f80a59154c4d","expiresOn":"2026-01-27 06:10:10 +0000"},{"name":"malikism","uuid":"7dbf6c03-0089-3cdf-8b33-52c15c4dcf19","expiresOn":"2026-01-25 02:41:42 +0000"}]
{"currentVersion":"1.21.4-60-0629524 (MC: 1.21.4)"}
[]
1766553281809:stop
1766553670404:d
1766553722747:k
1766553731948:stop
1766660831046:help
1766660946493:screen -r minecraft
1766660951113:q
1766660974237:stop
1768718704194:say lik
1768718734150:say file autoshutdown itu apaan
1768718753913:say oalah
1768718759934:say ada
1768719193518:stop

# Logs
logs/*.log.gz
logs/latest.log
plugins/spark/

# Minecraft runtime files
.console_history
usercache.json
banned-players.json
banned-ips.json
ops.json
whitelist.json

# Worlds (VERY LARGE)
world/
world_nether/
world_the_end/

# Crash reports
crash-reports/
[]
[]
settings:
  allow-end: true
  warn-on-overload: true
  permissions-file: permissions.yml
  update-folder: update
  plugin-profiling: false
  connection-throttle: 4000
  query-plugins: true
  deprecated-verbose: default
  shutdown-message: Server closed
  minimum-api: none
  use-map-color-cache: true
spawn-limits:
  monsters: 70
  animals: 10
  water-animals: 5
  water-ambient: 20
  water-underground-creature: 5
  axolotls: 5
  ambient: 15
chunk-gc:
  period-in-ticks: 600
ticks-per:
  animal-spawns: 400
  monster-spawns: 1
  water-spawns: 1
  water-ambient-spawns: 1
  water-underground-creature-spawns: 1
  axolotl-spawns: 1
  ambient-spawns: 1
  autosave: 6000
aliases: now-in-commands.yml

command-block-overrides: []
ignore-vanilla-permissions: false
aliases:
  icanhasbukkit:
  - version $1-

[4mUNIT FILE                                                                [0m[4m [0m[4mSTATE          [0m[4m [0m[4mPRESET  [0m
[0;4mproc-sys-fs-binfmt_misc.automount                                        [0m[0;4m [0m[0;4mstatic         [0m[0;4m [0m[0;4;38:5:245m-       [0m
-.mount                                                                   generated       [0;38;5;245m-       [0m
dev-hugepages.mount                                                       static          [0;38;5;245m-       [0m
dev-mqueue.mount                                                          static          [0;38;5;245m-       [0m
proc-sys-fs-binfmt_misc.mount                                             [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
run-lock.mount                                                            [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
sys-fs-fuse-connections.mount                                             static          [0;38;5;245m-       [0m
sys-kernel-config.mount                                                   static          [0;38;5;245m-       [0m
sys-kernel-debug.mount                                                    static          [0;38;5;245m-       [0m
sys-kernel-tracing.mount                                                  static          [0;38;5;245m-       [0m
[0;4mtmp.mount                                                                [0m[0;4m [0m[0;4mstatic         [0m[0;4m [0m[0;4;38:5:245m-       [0m
cups.path                                                                 [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
systemd-ask-password-console.path                                         static          [0;38;5;245m-       [0m
systemd-ask-password-plymouth.path                                        static          [0;38;5;245m-       [0m
[0;4msystemd-ask-password-wall.path                                           [0m[0;4m [0m[0;4mstatic         [0m[0;4m [0m[0;4;38:5:245m-       [0m
[0;4msession-2.scope                                                          [0m[0;4m [0m[0;4mtransient      [0m[0;4m [0m[0;4;38:5:245m-       [0m
accounts-daemon.service                                                   [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
alsa-restore.service                                                      static          [0;38;5;245m-       [0m
alsa-state.service                                                        static          [0;38;5;245m-       [0m
alsa-utils.service                                                        [0;1;31mmasked         [0m[0;1;31m [0m[0;1;32menabled [0m
anacron.service                                                           [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
apparmor.service                                                          [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
apt-daily-upgrade.service                                                 static          [0;38;5;245m-       [0m
apt-daily.service                                                         static          [0;38;5;245m-       [0m
apt-listchanges.service                                                   static          [0;38;5;245m-       [0m
autovt@.service                                                           [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
avahi-daemon.service                                                      [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
bluetooth.service                                                         [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
bolt.service                                                              static          [0;38;5;245m-       [0m
capsule@.service                                                          static          [0;38;5;245m-       [0m
colord.service                                                            static          [0;38;5;245m-       [0m
configure-printer@.service                                                static          [0;38;5;245m-       [0m
console-getty.service                                                     [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
console-setup.service                                                     [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
container-getty@.service                                                  static          [0;38;5;245m-       [0m
cron.service                                                              [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
cryptdisks-early.service                                                  [0;1;31mmasked         [0m[0;1;31m [0m[0;1;32menabled [0m
cryptdisks.service                                                        [0;1;31mmasked         [0m[0;1;31m [0m[0;1;32menabled [0m
cups-browsed.service                                                      [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
cups.service                                                              [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
dbus-fi.w1.wpa_supplicant1.service                                        [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.bluez.service                                                    [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.Avahi.service                                        [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.hostname1.service                                    [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.locale1.service                                      [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.login1.service                                       [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.ModemManager1.service                                [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.nm-dispatcher.service                                [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.timedate1.service                                    [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus-org.freedesktop.timesync1.service                                    [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dbus.service                                                              static          [0;38;5;245m-       [0m
debug-shell.service                                                       [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
display-manager.service                                                   [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
dpkg-db-backup.service                                                    static          [0;38;5;245m-       [0m
e2scrub@.service                                                          static          [0;38;5;245m-       [0m
e2scrub_all.service                                                       static          [0;38;5;245m-       [0m
e2scrub_fail@.service                                                     static          [0;38;5;245m-       [0m
e2scrub_reap.service                                                      [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
emergency.service                                                         static          [0;38;5;245m-       [0m
fstrim.service                                                            static          [0;38;5;245m-       [0m
fwupd-refresh.service                                                     static          [0;38;5;245m-       [0m
fwupd.service                                                             static          [0;38;5;245m-       [0m
gdm.service                                                               static          [0;38;5;245m-       [0m
gdm3.service                                                              [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
geoclue.service                                                           static          [0;38;5;245m-       [0m
getty-static.service                                                      static          [0;38;5;245m-       [0m
getty@.service                                                            [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
gnome-remote-desktop-configuration.service                                [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
gnome-remote-desktop.service                                              [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
grub-common.service                                                       [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
hwclock.service                                                           [0;1;31mmasked         [0m[0;1;31m [0m[0;1;32menabled [0m
ifup@.service                                                             static          [0;38;5;245m-       [0m
ifupdown-pre.service                                                      static          [0;38;5;245m-       [0m
ifupdown-wait-online.service                                              [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
iio-sensor-proxy.service                                                  static          [0;38;5;245m-       [0m
initrd-cleanup.service                                                    static          [0;38;5;245m-       [0m
initrd-parse-etc.service                                                  static          [0;38;5;245m-       [0m
initrd-switch-root.service                                                static          [0;38;5;245m-       [0m
initrd-udevadm-cleanup-db.service                                         static          [0;38;5;245m-       [0m
ipp-usb.service                                                           static          [0;38;5;245m-       [0m
keyboard-setup.service                                                    [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
kmod-static-nodes.service                                                 static          [0;38;5;245m-       [0m
kmod.service                                                              [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
ldconfig.service                                                          static          [0;38;5;245m-       [0m
logrotate.service                                                         static          [0;38;5;245m-       [0m
low-memory-monitor.service                                                [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
man-db.service                                                            static          [0;38;5;245m-       [0m
ModemManager.service                                                      [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
modprobe@.service                                                         static          [0;38;5;245m-       [0m
networking.service                                                        [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
NetworkManager-dispatcher.service                                         [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
NetworkManager-wait-online.service                                        [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
NetworkManager.service                                                    [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
nftables.service                                                          [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
nm-priv-helper.service                                                    static          [0;38;5;245m-       [0m
packagekit-offline-update.service                                         static          [0;38;5;245m-       [0m
packagekit.service                                                        static          [0;38;5;245m-       [0m
pam_namespace.service                                                     static          [0;38;5;245m-       [0m
playit.service                                                            [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
plymouth-halt.service                                                     static          [0;38;5;245m-       [0m
plymouth-kexec.service                                                    static          [0;38;5;245m-       [0m
plymouth-log.service                                                      [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
plymouth-poweroff.service                                                 static          [0;38;5;245m-       [0m
plymouth-quit-wait.service                                                static          [0;38;5;245m-       [0m
plymouth-quit.service                                                     static          [0;38;5;245m-       [0m
plymouth-read-write.service                                               static          [0;38;5;245m-       [0m
plymouth-reboot.service                                                   static          [0;38;5;245m-       [0m
plymouth-start.service                                                    static          [0;38;5;245m-       [0m
plymouth-switch-root-initramfs.service                                    static          [0;38;5;245m-       [0m
plymouth-switch-root.service                                              static          [0;38;5;245m-       [0m
plymouth.service                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
polkit.service                                                            static          [0;38;5;245m-       [0m
power-profiles-daemon.service                                             [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
powertop.service                                                          [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
ppp@.service                                                              [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
procps.service                                                            [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
quotaon-root.service                                                      static          [0;38;5;245m-       [0m
quotaon@.service                                                          static          [0;38;5;245m-       [0m
rc-local.service                                                          static          [0;38;5;245m-       [0m
realmd.service                                                            static          [0;38;5;245m-       [0m
rescue.service                                                            static          [0;38;5;245m-       [0m
rtkit-daemon.service                                                      [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
saned.service                                                             [0;1;31mmasked         [0m[0;1;31m [0m[0;1;32menabled [0m
saned@.service                                                            indirect        [0;1;32menabled [0m
screen-cleanup.service                                                    [0;1;31mmasked         [0m[0;1;31m [0m[0;1;32menabled [0m
serial-getty@.service                                                     [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
speech-dispatcher.service                                                 [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
speech-dispatcherd.service                                                [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
sudo.service                                                              [0;1;31mmasked         [0m[0;1;31m [0m[0;1;32menabled [0m
switcheroo-control.service                                                [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
system-update-cleanup.service                                             static          [0;38;5;245m-       [0m
systemd-ask-password-console.service                                      static          [0;38;5;245m-       [0m
systemd-ask-password-plymouth.service                                     static          [0;38;5;245m-       [0m
systemd-ask-password-wall.service                                         static          [0;38;5;245m-       [0m
systemd-backlight@.service                                                static          [0;38;5;245m-       [0m
systemd-battery-check.service                                             static          [0;38;5;245m-       [0m
systemd-binfmt.service                                                    static          [0;38;5;245m-       [0m
systemd-boot-check-no-failures.service                                    [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
systemd-bsod.service                                                      static          [0;38;5;245m-       [0m
systemd-confext.service                                                   [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-creds@.service                                                    static          [0;38;5;245m-       [0m
systemd-exit.service                                                      static          [0;38;5;245m-       [0m
systemd-firstboot.service                                                 static          [0;38;5;245m-       [0m
systemd-fsck-root.service                                                 enabled-runtime [0;1;32menabled [0m
systemd-fsck@.service                                                     static          [0;38;5;245m-       [0m
systemd-growfs-root.service                                               static          [0;38;5;245m-       [0m
systemd-growfs@.service                                                   static          [0;38;5;245m-       [0m
systemd-halt.service                                                      static          [0;38;5;245m-       [0m
systemd-hibernate-clear.service                                           static          [0;38;5;245m-       [0m
systemd-hibernate-resume.service                                          static          [0;38;5;245m-       [0m
systemd-hibernate.service                                                 static          [0;38;5;245m-       [0m
systemd-hostnamed.service                                                 static          [0;38;5;245m-       [0m
systemd-hwdb-update.service                                               static          [0;38;5;245m-       [0m
systemd-hybrid-sleep.service                                              static          [0;38;5;245m-       [0m
systemd-initctl.service                                                   static          [0;38;5;245m-       [0m
systemd-journal-catalog-update.service                                    static          [0;38;5;245m-       [0m
systemd-journal-flush.service                                             static          [0;38;5;245m-       [0m
systemd-journald-sync@.service                                            static          [0;38;5;245m-       [0m
systemd-journald.service                                                  static          [0;38;5;245m-       [0m
systemd-journald@.service                                                 static          [0;38;5;245m-       [0m
systemd-kexec.service                                                     static          [0;38;5;245m-       [0m
systemd-localed.service                                                   static          [0;38;5;245m-       [0m
systemd-logind.service                                                    static          [0;38;5;245m-       [0m
systemd-machine-id-commit.service                                         static          [0;38;5;245m-       [0m
systemd-modules-load.service                                              static          [0;38;5;245m-       [0m
systemd-network-generator.service                                         [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-networkd-persistent-storage.service                               static          [0;38;5;245m-       [0m
systemd-networkd-wait-online.service                                      [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-networkd-wait-online@.service                                     [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-networkd.service                                                  [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrextend@.service                                                static          [0;38;5;245m-       [0m
systemd-pcrfs-root.service                                                static          [0;38;5;245m-       [0m
systemd-pcrfs@.service                                                    static          [0;38;5;245m-       [0m
systemd-pcrlock-file-system.service                                       [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock-firmware-code.service                                     [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock-firmware-config.service                                   [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock-machine-id.service                                        [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock-make-policy.service                                       [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock-secureboot-authority.service                              [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock-secureboot-policy.service                                 [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock@.service                                                  static          [0;38;5;245m-       [0m
systemd-pcrmachine.service                                                static          [0;38;5;245m-       [0m
systemd-pcrphase-initrd.service                                           static          [0;38;5;245m-       [0m
systemd-pcrphase-sysinit.service                                          static          [0;38;5;245m-       [0m
systemd-pcrphase.service                                                  static          [0;38;5;245m-       [0m
systemd-poweroff.service                                                  static          [0;38;5;245m-       [0m
systemd-pstore.service                                                    [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
systemd-quotacheck-root.service                                           static          [0;38;5;245m-       [0m
systemd-quotacheck@.service                                               static          [0;38;5;245m-       [0m
systemd-random-seed.service                                               static          [0;38;5;245m-       [0m
systemd-reboot.service                                                    static          [0;38;5;245m-       [0m
systemd-remount-fs.service                                                enabled-runtime [0;1;32menabled [0m
systemd-rfkill.service                                                    static          [0;38;5;245m-       [0m
systemd-soft-reboot.service                                               static          [0;38;5;245m-       [0m
systemd-storagetm.service                                                 static          [0;38;5;245m-       [0m
systemd-suspend-then-hibernate.service                                    static          [0;38;5;245m-       [0m
systemd-suspend.service                                                   static          [0;38;5;245m-       [0m
systemd-sysctl.service                                                    static          [0;38;5;245m-       [0m
systemd-sysext.service                                                    [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-sysext@.service                                                   static          [0;38;5;245m-       [0m
systemd-sysusers.service                                                  static          [0;38;5;245m-       [0m
systemd-time-wait-sync.service                                            [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
systemd-timedated.service                                                 static          [0;38;5;245m-       [0m
systemd-timesyncd.service                                                 [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
systemd-tmpfiles-clean.service                                            static          [0;38;5;245m-       [0m
systemd-tmpfiles-setup-dev-early.service                                  static          [0;38;5;245m-       [0m
systemd-tmpfiles-setup-dev.service                                        static          [0;38;5;245m-       [0m
systemd-tmpfiles-setup.service                                            static          [0;38;5;245m-       [0m
systemd-tpm2-setup-early.service                                          static          [0;38;5;245m-       [0m
systemd-tpm2-setup.service                                                static          [0;38;5;245m-       [0m
systemd-udev-load-credentials.service                                     [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-udev-settle.service                                               static          [0;38;5;245m-       [0m
systemd-udev-trigger.service                                              static          [0;38;5;245m-       [0m
systemd-udevd.service                                                     static          [0;38;5;245m-       [0m
systemd-update-done.service                                               static          [0;38;5;245m-       [0m
systemd-user-sessions.service                                             static          [0;38;5;245m-       [0m
systemd-volatile-root.service                                             static          [0;38;5;245m-       [0m
udev.service                                                              [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
udisks2.service                                                           [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
upower.service                                                            [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
usb_modeswitch@.service                                                   static          [0;38;5;245m-       [0m
usbmuxd.service                                                           static          [0;38;5;245m-       [0m
user-runtime-dir@.service                                                 static          [0;38;5;245m-       [0m
user@.service                                                             static          [0;38;5;245m-       [0m
wacom-inputattach@.service                                                static          [0;38;5;245m-       [0m
wpa_supplicant-nl80211@.service                                           [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
wpa_supplicant-wired@.service                                             [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
wpa_supplicant.service                                                    [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
wpa_supplicant@.service                                                   [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
wtmpdb-update-boot.service                                                [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
[0;4mx11-common.service                                                       [0m[0;4m [0m[0;1;4;31mmasked         [0m[0;1;4;31m [0m[0;1;4;32menabled [0m
capsule.slice                                                             static          [0;38;5;245m-       [0m
machine.slice                                                             static          [0;38;5;245m-       [0m
[0;4muser.slice                                                               [0m[0;4m [0m[0;4mstatic         [0m[0;4m [0m[0;4;38:5:245m-       [0m
avahi-daemon.socket                                                       [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
cups.socket                                                               [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
dbus.socket                                                               static          [0;38;5;245m-       [0m
saned.socket                                                              [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
syslog.socket                                                             static          [0;38;5;245m-       [0m
systemd-creds.socket                                                      static          [0;38;5;245m-       [0m
systemd-hostnamed.socket                                                  static          [0;38;5;245m-       [0m
systemd-initctl.socket                                                    static          [0;38;5;245m-       [0m
systemd-journald-audit.socket                                             [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-journald-dev-log.socket                                           static          [0;38;5;245m-       [0m
systemd-journald-varlink@.socket                                          static          [0;38;5;245m-       [0m
systemd-journald.socket                                                   static          [0;38;5;245m-       [0m
systemd-journald@.socket                                                  [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-networkd.socket                                                   [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrextend.socket                                                  [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-pcrlock.socket                                                    [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-rfkill.socket                                                     static          [0;38;5;245m-       [0m
systemd-sysext.socket                                                     [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
systemd-udevd-control.socket                                              static          [0;38;5;245m-       [0m
[0;4msystemd-udevd-kernel.socket                                              [0m[0;4m [0m[0;4mstatic         [0m[0;4m [0m[0;4;38:5:245m-       [0m
[0;4mdev-disk-by\x2duuid-ff00f56f\x2d802c\x2d4845\x2d990b\x2da38d11028e7d.swap[0m[0;4m [0m[0;4mgenerated      [0m[0;4m [0m[0;4;38:5:245m-       [0m
basic.target                                                              static          [0;38;5;245m-       [0m
blockdev@.target                                                          static          [0;38;5;245m-       [0m
bluetooth.target                                                          static          [0;38;5;245m-       [0m
boot-complete.target                                                      static          [0;38;5;245m-       [0m
ctrl-alt-del.target                                                       [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
default.target                                                            [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
emergency.target                                                          static          [0;38;5;245m-       [0m
exit.target                                                               [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
factory-reset.target                                                      static          [0;38;5;245m-       [0m
final.target                                                              static          [0;38;5;245m-       [0m
first-boot-complete.target                                                static          [0;38;5;245m-       [0m
getty-pre.target                                                          static          [0;38;5;245m-       [0m
getty.target                                                              static          [0;38;5;245m-       [0m
graphical.target                                                          static          [0;38;5;245m-       [0m
halt.target                                                               [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
hibernate.target                                                          static          [0;38;5;245m-       [0m
hybrid-sleep.target                                                       static          [0;38;5;245m-       [0m
initrd-fs.target                                                          static          [0;38;5;245m-       [0m
initrd-root-device.target                                                 static          [0;38;5;245m-       [0m
initrd-root-fs.target                                                     static          [0;38;5;245m-       [0m
initrd-switch-root.target                                                 static          [0;38;5;245m-       [0m
initrd-usr-fs.target                                                      static          [0;38;5;245m-       [0m
initrd.target                                                             static          [0;38;5;245m-       [0m
kexec.target                                                              [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
local-fs-pre.target                                                       static          [0;38;5;245m-       [0m
local-fs.target                                                           static          [0;38;5;245m-       [0m
multi-user.target                                                         static          [0;38;5;245m-       [0m
network-online.target                                                     static          [0;38;5;245m-       [0m
network-pre.target                                                        static          [0;38;5;245m-       [0m
network.target                                                            static          [0;38;5;245m-       [0m
nss-lookup.target                                                         static          [0;38;5;245m-       [0m
nss-user-lookup.target                                                    static          [0;38;5;245m-       [0m
paths.target                                                              static          [0;38;5;245m-       [0m
poweroff.target                                                           [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;31mdisabled[0m
printer.target                                                            static          [0;38;5;245m-       [0m
reboot.target                                                             [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
remote-fs-pre.target                                                      static          [0;38;5;245m-       [0m
remote-fs.target                                                          [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
rescue.target                                                             static          [0;38;5;245m-       [0m
rpcbind.target                                                            static          [0;38;5;245m-       [0m
runlevel0.target                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
runlevel1.target                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
runlevel2.target                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
runlevel3.target                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
runlevel4.target                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
runlevel5.target                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
runlevel6.target                                                          [0;1;32malias          [0m[0;1;32m [0m[0;38;5;245m-       [0m
shutdown.target                                                           static          [0;38;5;245m-       [0m
sigpwr.target                                                             static          [0;38;5;245m-       [0m
sleep.target                                                              static          [0;38;5;245m-       [0m
slices.target                                                             static          [0;38;5;245m-       [0m
smartcard.target                                                          static          [0;38;5;245m-       [0m
sockets.target                                                            static          [0;38;5;245m-       [0m
soft-reboot.target                                                        static          [0;38;5;245m-       [0m
sound.target                                                              static          [0;38;5;245m-       [0m
ssh-access.target                                                         static          [0;38;5;245m-       [0m
storage-target-mode.target                                                static          [0;38;5;245m-       [0m
suspend-then-hibernate.target                                             static          [0;38;5;245m-       [0m
suspend.target                                                            static          [0;38;5;245m-       [0m
swap.target                                                               static          [0;38;5;245m-       [0m
sysinit.target                                                            static          [0;38;5;245m-       [0m
system-update-pre.target                                                  static          [0;38;5;245m-       [0m
system-update.target                                                      static          [0;38;5;245m-       [0m
time-set.target                                                           static          [0;38;5;245m-       [0m
time-sync.target                                                          static          [0;38;5;245m-       [0m
timers.target                                                             static          [0;38;5;245m-       [0m
tpm2.target                                                               static          [0;38;5;245m-       [0m
umount.target                                                             static          [0;38;5;245m-       [0m
[0;4musb-gadget.target                                                        [0m[0;4m [0m[0;4mstatic         [0m[0;4m [0m[0;4;38:5:245m-       [0m
anacron.timer                                                             [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
apt-daily-upgrade.timer                                                   [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
apt-daily.timer                                                           [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
apt-listchanges.timer                                                     [0;1;31mdisabled       [0m[0;1;31m [0m[0;1;32menabled [0m
dpkg-db-backup.timer                                                      [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
e2scrub_all.timer                                                         [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
fstrim.timer                                                              [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
fwupd-refresh.timer                                                       [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
logrotate.timer                                                           [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
man-db.timer                                                              [0;1;32menabled        [0m[0;1;32m [0m[0;1;32menabled [0m
systemd-tmpfiles-clean.timer                                              static          [0;38;5;245m-       [0m

335 unit files listed.

#By changing the setting below to TRUE you are indicating your agreement to our EULA (https://aka.ms/MinecraftEULA).
#Wed Dec 24 11:52:36 WIB 2025
eula=true


#!/bin/bash
while true; do
  echo "[keepalive] server running - $(date)"
  sleep 300
done
[
  {
    "uuid": "3111e11d-a8d8-38cb-91d5-3634898fe22d",
    "name": "Malikism",
    "level": 4,
    "bypassesPlayerLimit": false
  },
  {
    "uuid": "496383ab-814d-3e00-8796-9567464839f5",
    "name": "fikrahmalas",
    "level": 4,
    "bypassesPlayerLimit": false
  }
]

# Menkrep-Anjay
just try2

Run Server: java -Xmx14G -Xms8G -jar server.jar --nogui

Run Playit: playit
#Minecraft server properties
#Sun Jan 18 06:41:40 UTC 2026
accepts-transfers=false
allow-flight=false
allow-nether=true
broadcast-console-to-ops=true
broadcast-rcon-to-ops=true
bug-report-link=
debug=false
difficulty=normal
enable-command-block=true
enable-jmx-monitoring=false
enable-query=false
enable-rcon=false
enable-status=true
enforce-secure-profile=true
enforce-whitelist=false
entity-broadcast-range-percentage=100
force-gamemode=false
function-permission-level=2
gamemode=survival
generate-structures=true
generator-settings={}
hardcore=false
hide-online-players=false
initial-disabled-packs=
initial-enabled-packs=vanilla
level-name=world
level-seed=
level-type=minecraft\:normal
log-ips=true
max-chained-neighbor-updates=1000000
max-players=20
max-tick-time=60000
max-world-size=29999984
motd=§aSelamat datang di server §d§k- §bMenkrepAnjay §d§k- §e§l\!
network-compression-threshold=256
online-mode=false
op-permission-level=4
pause-when-empty-seconds=-1
player-idle-timeout=0
prevent-proxy-connections=false
pvp=true
query.port=25565
rate-limit=0
rcon.password=
rcon.port=25575
region-file-compression=deflate
require-resource-pack=true
resource-pack=https\://drive.google.com/uc?id\=1Uocguogw3fw_TvWnYVyXbVqeu1kvh7Xg
resource-pack-id=
resource-pack-prompt=
resource-pack-sha1=b752181fa17cf99a67bc46a2c1569be621021493
server-ip=
server-port=25565
simulation-distance=10
spawn-monsters=true
spawn-protection=0
sync-chunk-writes=true
text-filtering-config=
text-filtering-version=0
use-native-transport=true
view-distance=10
white-list=false
