Access to the latest Systemcore OS builds and cross-compilation resources.
Releases are automatically published and may contain bugs.

By downloading Limelight Software, you agree to the EULA at https://docs.limelightvision.io/eula

NEW IMAGES MUST BE FLASHED WITH HARDWARE MANAGER VERSION 2.0.7 OR THE WEB-BASED OTA PROCESS (See SystemcoreTesting Repo)

* Beta builds are for Beta Hardware. Beta Hardware units have configuration buttons.
* Alpha builds are for the original Alpha Hardware.

## 2027.1.0 for [Official Units and Beta Units](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.1.0-beta-release-271), [Alpha Units](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.1.0-alpha-441)

### Packages
* AdvantageScopeLite: 2027.0.0 Alpha 6 -> 2027.0.0 Beta 1
* Blocks: 0.8 -> 0.9

### Versioning
* Year.Major.Minor, Year.Major should match for image, WPILib and the DS

### Kernel
* Update to 6.12.121 for RT performance improvements
* Backport `807e0d187da4` from 6.18
* Backport `ba16ad3c8769` from 7.3
* Added "sctp: Track runs of contiguous fragments in reassembly" by Austin Schuh

### DS
* The NI DS is no longer supported.

### CAN Bus
* CAN frame timestamps now come from the controllers in the system clock time base

| Software | Drift vs. System Clock | Timestamp Error |
|---|---|---|
| Stock Linux driver | 13.5 ppm (0.8 ms per minute, 49 ms per hour) | NA |
| Baseline Systemcore (Releases 1 - 18) | None | 0.24 ms late on average, up to 1.5 ms late |
| 2027.1.0 | None | 2 us typical, 8 us worst in test with 80% util on both s0 and s1 |

* Change "Admin Down" to "Configuring" in CAN Bus card
* MRCLib API wrapper for CAN Bus configuration

### USB 3 Camera Support
* Support and default calibration for USB3.0 Thrifty Cam
* Add USB Link speed check. ThriftyCam exposes YUYV (USB 3 only) and MJPEG Modes.

### Vision
* AprilTag Corner accuracy improvement
* Add `cnoise` (corner noise), `cnoise_n` (number of frames incorporated into measurement) and `tiltsig` (tilt uncertainty)

### IMU
* IMU fused yaw accuracy improvement

### Disk IO
* Max time before written data is flushed: 30s -> 1s
* flusher wake interval: 5s -> .5s
* Journal commit interval: 5s -> 1s

### UI
* Double click robot log window header to maximize
* IPK Restart button becomes start button if service is stopped


### Motioncore 0.8.0 (Motioncore will auto update over CAN Bus as long as 0.7.0 or later has been manually installed)
* Various optimizations mitigate RX overflows on device ports
* Shorted banks auto-restart with backoff
* Error reporting improvements

## [ALPHA 18](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-alpha18-422) and [BETA 18](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-beta18-252)

### Support Bundle
* Opt-in robot log inclusion
![supportbundlerobotlogs](https://ik.imagekit.io/llimi/controlsystem/sblogs)
* Ghost-CSA updated with upload progress bar and acceptance of included robot logs and robot code

### CAN Bus
* Vendors can use the new configuratoin API instead of handwritten snippets to configure Systemcore CAN Buses
* MRCLib API wrapper coming soon
* Heartbeat timing improved
* When a bus is configured with FD capability, the heartbeat on that bus is upgraded to a 64 Byte frame with BRS
* Datetime removed from heartbeat
* A Bus's own transmitted frames no longer implement the bus's RX statistics
* CAN Bus UI reports admin-down vs fault-down
* CAN Bus UI reports can bus owner if one has been assigned
![admindown](https://ik.imagekit.io/llimi/controlsystem/admindown?updatedAt=1793142196316)

### USB
* Systemcore no longer mounts EFI system partitions (GPT type GUID and MBR 0xef).

### Wi-Fi
* PASSWORD and password rejected as possible passphrases.

### Package Installation
* Package installation is more memory-efficient
* Robot program is stopped during package installation and restarted on success/failure.

### OTA Updates
* Fix rare halt on first boot after OTA update

### Other
* Update Blocks to 0.8.1
* Update WPILib, Related software to latest
* The connectivity card now shows the clock source as NTP, RTC or "not set"

## [Alpha 17](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-alpha17-403) and [Beta 17](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-beta17-233)

Updates in release 17 are largely based on SoCal Showdown experiences:

### Random Reboots Addressed
* System lockup/hardware watchdog reboot reproduced and fixed.

### Wi-Fi (BREAKING CHANGE)
* Wi-Fi SSID and Password are based on serial number. If Password has not been overwritten, it is displayed on screen.
* Users can modify the SSID Prefix alone. The SSID Suffix is locked and unique per-unit.
* If the Wi-Fi password has not been changed from the per-unit default, it is displayed on the first line of the OLED display. It can also be viewed in the web UI.
* Wi-Fi changes are blocked while connected to FMS. FMS-driven request denial will likely expand to cover other features.
* (Initial plumbing to disable WiFi when connected to FMS. Full functionality to be enabled in release 18. WiFi restores on boot if not disabled in UI.)

### CAN Bus
* Increase drop-free CAN FPS per SPI Bus by at least 30%. FPS/SPI Bus is now 17k frames. 

Testing the shared can_s3 + can_s4 at 5Mbps FD:

**Shared 5Mbps FD CAN Buses Before Release 17**

| FD Frame Data-Field Size | CAN Bus Utilization When First Dropped Frame Occurs | Combined Frames-Per-Second When First Dropped Frame Occurs |
|---|---|---|
| 64 B | Zero drops at 100% utilization on both buses simultaneously | Zero drops at 11.2k |
| 32 B | 69% on both buses simultaneously | 11.3k |
| 16 B | 50% on both buses simultaneously | 11.0k |
| 8 B  | 43% on both buses simultaneously | 11.7k |

**Shared 5Mbps FD CAN Buses After Release 17**

| FD Frame Data-Field Size | CAN Bus Utilization When First Dropped Frame Occurs | Combined Frames-Per-Second When First Dropped Frame Occurs |
|---|---|---|
| 64 B | Zero drops at 100% utilization on both buses simultaneously | Zero drops at 11.2k |
| 32 B | Zero drops at 100% utilization on both buses simultaneously | Zero drops at 17.1k |
| 16 B | 80% on both buses simultaneously | 17.7k |
| 8 B  | 65% on both buses simultaneously | 17.7k |

The drop-free ceiling has risen from ~11k to ~17.7k combined frames per second.

Testing a single bus, can_s2, at 5Mbps FD:

**Individual 5Mbps FD CAN Bus Before Release 17**

| FD Frame Data-Field Size | CAN Bus Utilization When First Dropped Frame Occurs | Frames-Per-Second When First Dropped Frame Occurs |
|---|---|---|
| 64 B | Zero drops at 100% utilization | Zero drops at 5.6k |
| 32 B | Zero drops at 100% utilization | Zero drops at 8.6k |
| 16 B | Zero drops at 100% utilization | Zero drops at 11.8k |
| 8 B  | 73% | 9.9k |

**Individual 5Mbps FD CAN Bus After Release 17**

| FD Frame Data-Field Size | CAN Bus Utilization When First Dropped Frame Occurs | Frames-Per-Second When First Dropped Frame Occurs |
|---|---|---|
| 64 B | Zero drops at 100% utilization | Zero drops at 5.6k |
| 32 B | Zero drops at 100% utilization | Zero drops at 8.6k |
| 16 B | Zero drops at 100% utilization | Zero drops at 11.8k |
| 8 B  | Zero drops at 100% utilization | Zero drops at 14.3k |

Single Buses are now drop-free no matter the frame size

In practice, FD-Buses are unlikely to utilize smaller frame sizes.

* Fix "Hz" column in CAN Bus Monitor to properly handle coalesced frames

### Kernel
* 6.12.77 to 6.12.112

### EEPROM Firmware Update Web UI
* Add EEPROM firmware version diagnostics and update tool to settings page. 


### OTA
* Separate "Retain Robot Code" and "Retain Robot Logs" checkboxes in the OTA UI. Logs are huge and add time to OTA updates.
* Show Disk Util metrics next to each OTA checkbox
* Default Retain Robot Logs to false (rev logs may sneak through until revlib updates arrive)
* Kill robot code during OTA, Restart on failure
* Add resilience against TCP loss and silent disconnections. ~10sec timeout
  * OTA updates could be killed by changes to unrelated network interfaces. Chromium and Windows both seem to contribute to this.

### Support Bundle Generator & Ghost CSA
Ghost CSA was a great help during the event, in some cases finding issues in under 60 seconds while support personnel were loading manual log analysis tools. Teams started using the tool on their own to fix robot issues without support.
* Add option to include robot program. This may expose robot code (warning displayed)

### Diagnostics
* More frequent journal flushing
* pstore enabled, retain separately
* (progress) separate system wpilog with system diagnostics

### IMU Recovery Path
rtsubsystem watchdog reset triggered by host reboot during a transaction could place the imu in a state that required a modified reconfiguration path.

### Other
Fix white-text-on-white-background banners 
Blocks 0.6 to 0.8
Add uptime and reboot count to the System Snapshot Connectivity Card.

## [Alpha 16](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-alpha16-391) and [Beta 16 ](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-beta16-221)

* Improve radio connectivity
* Supports Canivore packages for release 15.
  
### DHCP Fixer 
*  Radio IP assignment could break if teams made manual networking changes before release 16. Add on-boot fixup logic to ensure robot.local always works.


## [Alpha 15](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-alpha15-390) and [Beta 15](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-beta15-220) (REQUIRES WPILIB ALPHA 7 OR LATER)

### Boot Times
 * Reduce Boot -> Wi-Fi, Eth, USBC, Robot Code time by ~2.2 seconds
 * Reduce Boot -> screen-on time by ~2.9 seconds.

### Package Updates
* Add AdvantageScope-Lite Alpha 6
* Update Blocks to 0.6

### Memory Utilization
 * Reduce memory utilization of any active vision processes on systemcore
 * Reduce memory utilization of language-based image classifiers (~170MB saved per instance, combining visionserver + hailo runtime)
 * Improve accuracy of process memory column (from RSS to PSS)

### Watchdogs
 * Add reboot watchdog, systemd watchdog, RP1 peripheral watchdogs
 * Add automatic shutdown at sustained 95C CPU temp

### USB Boot
 * Add USB Boot capability
 * In hardware manager 2.0.12, the bootloader tab allows teams to change the boot source from (EMMC with USB Fallback) to (USB Only)
 * In hardware manager 2.0.12, teams can flash USB Drives attached to Systemcore or USB Drives attached to the host machine if the (Show USB flash drives) checkbox is checked
 * Systemcores booted from USB can be OTA updated with systemcore-usb .llupdate files.
 * OTA refuses USB .llupdates on EMMC booted Systemcores and vice-versa
 * Systemcores booted from EMMC will not mount any partitions from a USB Drive with a Systemcore USB Boot image
 * USB image artifacts are not yet public
 * The settings page indicates a USB-booted Systemcore with the -usb suffixed hardware type
 * ![hwtypeusb](https://ik.imagekit.io/llimi/controlsystem/hwtype.png)

### Motioncore
 * Add Motioncore OTA update on boot (Requires Motioncore 0.7.0 manual installation over USB)
 * Motioncore device communication is halted during OTA updates.
 * Motioncore device ports are powercycled after OTA updates are complete
 * Motioncore OTA progress, attempt flag, success flag posted to internal /mc/ota table.
 * Robot code is stopped during OTA updates and restarted after OTA success
 <img width="261" height="71" alt="image" src="https://github.com/user-attachments/assets/232fc480-9430-40ca-b05e-b2b63f7277c4" />

### Motioncore FW 0.7.0 + 0.7.1
* Enable OTA Updates
* Bank light blink pattern during OTA update
* Fix false-flag RX overflows on Motioncore FD port. In some cases, users would observe a periodic false RX overflow.
* Systemcore power rail is never disabled outside of short circuit cases. Reduces boot time.
* Various tweaks

### Other
 * Fix bug in image capture pipeline that was effectively capping FPS below capture FPS. (EG, viewfinder pipelines on 30FPS cameras now capture at 30FPS instead of 28)
 * More detailed EMMC health display
 * Beta OLED displays stay on. They operate with reduced brightness and framerate after a period of no-motion rather than turning off. Alpha OLED displays continue to turn off after the no-motion period.
 * Fix kernel toolchain misalignment introduced in release 14


## [Alpha 14](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-alpha14-380) and [Beta 14](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-beta14-210) (BREAKING CHANGES - REQUIRES WPILIB ALPHA 7)

Before updating, ensure vendors have added device support for WPILIB Alpha 7

### Boot Cleanup
 * Reduce Boot -> Wi-Fi/Eth Connectivity time by ~.9 seconds
 * Reduce Boot -> USBC connectivity time by ~5.2 seconds
 * Reduce Boot -> Robot Code time by ~.9 seconds
 * Reduce Boot -> Screen-On time by ~5.3 seconds (~14 seconds now)
 * Address failed tty service
 * Service ordering updates

### IMU
 * Significantly improve IMU no-motion yaw drift.

### OS
 * 802.11w PMF support
 * Remove some tracing/debug capability
 * Update internal WPILib to 2027 alpha 7
 * Significant reduction in cpu utilization of io and diagnostics services
 * Add system log prints when RAM utilization exceeds threshold
 * CAN Bus watchdog is robust against rapid failures in succession

### UI Updates
 * Add Support Bundle Generator top-level tab
 * Update Elastic to latest on whep branch
 * EMMC Health added to UI Header's fault report window
 * Add storage usage to UI header
 * Update Storage Devices page
 * Remove RSL Unplug/Fault state and count from faults window
 * Change IMU mount orientation tester from radio button to drop down
 * Add tooltips for all header information and all fault types
 * Add tooltips around System Snapshot page
 * Remove live graphs from System Snapshot page
 * Add live robot program log and connectivity summary tile to System Snapshot page
 * Fix duplicate package descriptions in Package Tile tooltip and package manager
 * Add 'Download Log' button to each service row
 * Add Ports, Firewall system views
 * Full screen camerastreams page supports camera name routes
 * Add UI translations
 * Update 3D model in IMU visualizer

### Vision
* Built in vision supports wpilib change from us to ns
* Cameras Tab: Add button to bring user to a full-screen video stream viewer
* Config Tab: Add ability to reset all vision pipelines for any any of the four USB vision instances.
* Config Tab: Add ability to disable USB camera capture for individual USB ports
* Quell warnings caused by buggy MJPEG implementation on some C270 models
* Add support for the third known Logitech C270 variant
* Address C270 edge case failure that occurs when sharpness, contrast, and saturation are maxed-out simultaneously
* Guard against failures caused by mis-identified cameras.
* Fix 2MP cameras crash looping in some cases
* All vision updates, including robot code pipeline overrides from deploy folder and robot code shared fmaps from deploy folder.
* Red calibration page banner if truly generic/random calibration is in use (EG unsupported USB camera without LL default cal).
* Display "Default Calibration for <Cam Name> if LL default cal is in use for supported USB camera.
* Fix snapshot thumbnail caching in vision instances


#### Add default calibrations for:
* Arducam OV9281 USB
* Arducam OV9782 / goBILDA Global
* Arducam OV2311 USB
* Innomaker OV9281 USB
* Waveshare OV9281 USB
* UC60 / goBILDA Rolling
* Logitech Brio 101
* Logitech Brio 100
* Logitech C270 (960p, Model A)
* Logitech C270 (720P, Model B)
* Logi C270 HD (720P, Model C)
* Logitech C310
* NexiGo N60 FHD
* Microsoft LifeCam HD-3000
* Sony PS3 Eye (blue-dot lens)
* ThriftyBot ThriftiestCam
* Logitech C930
* Logitech C920 Family
* Logitech C922 Pro Stream
* Logitech 1080P Pro Stream

 
## [Alpha 13](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-alpha13-367) and [Beta 13](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-2027.0.0-beta13-197)

### Can Bus Updates
 * Fix CAN Bus freezing under high load  (https://github.com/wpilibsuite/SystemcoreTesting/issues/342)
 * Fix CAN Bus frame drops under high load  (https://github.com/wpilibsuite/SystemcoreTesting/issues/342)
 * Fix latency spikes during CAN Bus RX Frame Processing  (https://github.com/wpilibsuite/SystemcoreTesting/issues/342)
 * Enable can frame coalescing by default for 1Mbps Can 2.0 and Motioncore CAN FD

### CAN Bus Web UI Updates
 * Fix CAN utilization metrics in Web UI and Driverstation
 * Add FPS, Sample point, Nominal bitrate (FD ONLY) to the hardware snapshot window
![canutil](https://ik.imagekit.io/llimi/controlsystem/canbusutil.png)
 * Display warning when user exceeds max utilization recommendation (90%) for any of the 5 primary CAN Buses
![can100](https://ik.imagekit.io/llimi/controlsystem/canbus100.png)
 * Display warning when user approaches frame rate limit for any individual CAN Bus or CAN Bus pair
 * Display warning when CAN BUS controllers report dropped frames
![canhoverwarning](https://ik.imagekit.io/llimi/controlsystem/canhoverwarning.png)
 * Add "CHECK CAN BUS" to UI header in all windows to make CAN Bus health warnings as visible as possible
![checkcanbus](https://ik.imagekit.io/llimi/controlsystem/checkcanbus.png)
 
### Vision Updates
 * Fix flickering gray pixel regions while using certain high-throughput video modes such as 1MP 90FPS. (https://github.com/wpilibsuite/SystemcoreTesting/issues/348)
 * Fix some logitech cameras mis-reporting gain sliders (https://github.com/wpilibsuite/SystemcoreTesting/issues/350)
 * Add on-screen info regarding practical exposure limits, gain slider behavior during auto exposure for certain cameras, and so on. (https://github.com/wpilibsuite/SystemcoreTesting/issues/357)
 * Clicking on a camera tile creates a new browser tab (https://github.com/wpilibsuite/SystemcoreTesting/issues/354)
 * Add "Reset to Default" Buttons to most sliders that enable when the user has modified value such that it no longer matches the default value
 * Add "Reset Pipeline" button to vision instance headers to reset all pipeline configurations (https://github.com/wpilibsuite/SystemcoreTesting/issues/355)
 * Thriftiest Cam Support (this camera will not support Auto Exposure for now) 
 * NexiGo F60 UHD Camera Support

### Other
* Add the ability to change SmartIO types in the hardware snapshot pages. When a user enables IO type editing, robot code is stopped. Robot code restarts when the user is finished editing. (https://github.com/wpilibsuite/SystemcoreTesting/issues/312)
* Reduce CPU utilization of io and diagnostics services
* Disable WiFi powersave features
* Hailo 4.23.0 -> 4.24.0
* OTA Update UI now presents options to retain team number, wifi settings, vision pipelies, and so on (defaulted true)
* Add rate/velocity and velocity window to rising/falling edge counters (pending wpilib update)
* Robot service startup cleanup (https://github.com/wpilibsuite/SystemcoreTesting/issues/290)

## [Alpha 12](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-alpha-12-354) and [Beta 12](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-beta-12-184)

### OTA Updates
* If you are running alpha/beta 11, you can update to this release using the .llupdate file and the new OTA (over-the-air) update feature in the Web UI's 'settings' tab. 

### Vision
* Add USB 2.0 camera support to all four USB Ports. Navigate to the "cameras" tab in the SC UI to view attached cameras and Hailo accelerators.
* See the LimelightVision.md file in SystemcoreTesting for more information on the new vision API.
* Add Limelight Smart Camera support. Support USB Limelights (LL3A, LL3G) and ethernet Limelights (LL4, LL3, LL2, etc)
* The built-in elastic package supports WEBRTC Streams from all USB cameras and Limelights
* The cameras tab serves as a portal for all attached usb cameras and limelights (robot.local/cameras)
* The camerastreams page provides a full-screen stream interface for robot operators (robot.local/camerastreams)
* Streams and pipeline UIs should work no matter how Limelights are connected (eth/usb) and how DS hardware is connected (eth, usb, wifi).
* Add 18 curated USB cameras
 * Hand-selected video modes
 * Fixes for various UVC firmware bugs
 * On-screen warnings for cameras that won't perform well (Some C270 models, for example).
 * Per camera default calibrations not complete
 * All USB cameras, whether curated or non-curated, present normalized control slider values.
* Add Hailo support for cameras attached to USB Ports 0 and 1.

### Performance
* Drop IO Update frequency to 500hz.
* canbussniffer drops to 0% CPU Util in paused state
* motioncorevisualizer drops to ~0% cpu util unless motioncore is attached
* Decrease cpu utilization of several built-in services
* Enable CPU frequency scaling
* Reduce Systemcore idle temperature

### Misc
* Fix canbus util percentages in new Driver Station
* Support a301 release 15 decoding in Motioncorevisualizer
* Add ability to control A301 from RHWC without Driverstation enablement
* Smoother cpu util graphs/reading in web UI
* Motioncore UI improved with proper resizing on both axes, reduced visual noise, and an improved color scheme.

### Firmware 
* Unwrapped/wrapped, trimmed/untrimmed imu fused yaw readings are now available (pending wpilib update)
* IMU faults addressed
* Add Quadrature encoder support (pending wpilib update)

## [Alpha 11](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-alpha-11-320) and [Beta 11](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-beta-11-150)

### OS

* OS Flash time reduced: 6 minutes -> ~46-48 seconds on windows
* Unzipped image size reduced: 14.5GB -> 1.8GB (closes https://github.com/wpilibsuite/SystemcoreTesting/issues/230)
* Image download size reduced: 1.05GB -> ~580MB 
* rootfs partitions expand on first boot
* Add venv support and pip support to system python
* Add common python package dependencies (gunicorn, flask-sqlalchemy, requests)
* Update system wpilib, scservices, and mrccomm to latest
* WiFi Improvements
  * 5GHz access point now supports (working) selectable channel widths: 20, 40, and 80 MHz. Defaults to 20 MHz.
  * Correct HT40 (40 MHz) and VHT80 (80 MHz) operation, including the proper secondary-channel offset (HT40+/−) and 80 MHz center-frequency.
  * Validated 20/40/80 MHz operation end-to-end on beta hardware; 80 MHz negotiates real VHT80 client rates (>=390 Mbit/s).
* Boot Time Improvements
  * Shave 9 seconds off WiFi AP automatic channel selection
  * Shave additional 9-10 seconds off AP initialization in both automatic channel and static channel configurations
  * Shave 3.5 seconds off general system readiness time (canbus, systemd)
  * Boot->AP readiness with automatic channel selection time reduced by ~19 seconds
  * Boot->AP readiness with static channel selection reduced by 9-10 seconds


### Web Interface
* Channel Width selector presents explicit 20 / 40 / 80 MHz options and is positioned above channel selection.
* Channels that cannot anchor the selected width are grayed out and labeled incompatible. Widening the channel auto-snaps an incompatible manual channel back to Auto.
* "Channel" is relabeled "Primary Channel" at 40/80 MHz, with a tooltip explaining that wider channels select the primary 20 MHz sub-channel within a fixed block.
* Editor displays the channel block, center frequency, primary channel, HT40 mode, and secondary channel for the current selection.
* Wireless view (System Tab) now shows the active channel block, HT40, etc.
* Wireless view notes when radio relocates the primary channel within block during coexistence scan

![selector](https://ik.imagekit.io/llimi/controlsystem/wifiselector_11.png)

* 20MHz:
  * ![20](https://ik.imagekit.io/llimi/controlsystem/wifi20mhz_11.png)
* 40MHz:
  * ![40](https://ik.imagekit.io/llimi/controlsystem/wifi40mhz_11_swap.png)
* 80MHz:
  * ![80](https://ik.imagekit.io/llimi/controlsystem/wifi80mhz_11_swap.png)
  * ![80noswap](https://ik.imagekit.io/llimi/controlsystem/wifi80mhz_11_noswap.png)

## [Alpha 10 and Beta 10](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-release-10)

### OS

* Linux 6.6.45 with preemption patches → 6.12.77 with built-in preemption
* 4k page size → 16K page size
* Java 21 → Java 25 (adoptium)
* GCC12 → GCC14
* Python 3.12 → Python 3.13.12
* TensorFlow 2.5 → 2.16.1
* Flatbuffers 2 → 23
* Update WiFi driver binaries
* Enable kernel module compression
* Removed EEE patches (mainlined)
* Add 2GB storage to each user partition, reduce out-of-the-box storage utilization
* 2.4Ghz WiFi is locked to 20mhz channel widths to minimize interference in congested environments.
* Systemcore USB-Ethernet IP Addresses have changed: 172.26.0.1 for Windows users, 172.27.0.1 for Linux and MacOS users.
* New partition layout
* Can Bus Sniffer shutdown hang fixed (ttps://github.com/wpilibsuite/SystemcoreTesting/issues/223)

### Web Interface

* Packages with ``X-Https`` enabled in their control files will force the Systemcore UI to present https URLs.
* Packages with ``X-Services`` populated with a comma-delimited list of services will present with restart and stop buttons that reset and stop the listed services
* Check packagemanager health before allowing package installation. Users are warned to check power/connectivity to Systemcore if health check fails. Addresses UX issue where user attempts package install on a cached web interface without Systemcore connectivity
* Add Live package install logs
* Add initial "Wireless" view to the System Tab to present diagnostic info pertaining to WiFi and Bluetooth
* ![wireless](https://ik.imagekit.io/llimi/controlsystem/wirelessview.png)

* Add RT priority, CPU affinity, nice values, RT scheduler policy to each process in the Process View
* ![rt](https://ik.imagekit.io/llimi/controlsystem/rtprio0.png)
* ![rt1](https://ik.imagekit.io/llimi/controlsystem/rtprio1.png)


* Fix some rev canbus spec values parsing with incorrect endian-ness


## [Alpha 9](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-alpha-9-182) & [Beta 9](https://github.com/LimelightVision/systemcore-os-public/releases/tag/limelightosr-beta-9-12)
### OS
* Improved RT Subsystem watchdog reset handling
* Add canbusloadmon, canbussniffer
* License text included with public releases (https://github.com/wpilibsuite/SystemcoreTesting/issues/188)
* Automatically apply new wlan0 and eth0 configurations (https://github.com/wpilibsuite/SystemcoreTesting/issues/79) (https://github.com/wpilibsuite/SystemcoreTesting/issues/182)

### Firmware
* PWM outputs will never enable unless robot is enabled and not browning out.
* PWM outputs set to 1500us for 60ms (interruptible) and then turn off after brownout, robot disable, or broken host USB connection (100ms)

### Web Interface
* Can bus load metrics are far more accurate (https://github.com/wpilibsuite/SystemcoreTesting/issues/73)
* Add Can Bus Monitor. Upload DBC or REV JSON decoder spec files to decode can frames in real-time  (https://github.com/wpilibsuite/SystemcoreTesting/issues/131)
 * Group by device in "FIRST" Mode
 * See decoded signals in frame detail pane.
 * Video: https://vimeo.com/1146967580?share=copy&fl=sv&fe=ci
 
![canbusmonitor](https://ik.imagekit.io/llimi/controlsystem/canbus_monitor2.png)

## Alpha 8 & Beta 8 (BETA RELEASE 7 FOR NEW BETA HARDWARE, ALPHA RELEASE 177 FOR ORIGINAL ALPHA HARDWARE)

OS FOR ALPHA HARDWARE: https://github.com/LimelightVision/systemcore-os-public/releases/tag/Limelight_SYSTEMCORE-177

OS FOR BETA HARDWARE: https://github.com/LimelightVision/systemcore-os-public/releases/tag/Limelight_SYSTEMCOREBETA-7


### OS
* Picoflasher runs in a loop and ignores non-internal RP2350s. Works alongside new RP2350 watchdog reset behavior. (https://github.com/wpilibsuite/SystemcoreTesting/issues/185)
* Rewritten USB automount script. Directories are created and removed alongside USB Drives, all delays have been removed, and lowercase symlinks have been added to match the roboRIO. The new beta hardware is required for solid USB 3 drive mounts. (https://github.com/wpilibsuite/SystemcoreTesting/issues/155)
* Add user-space CAN Bus watchdog service to handle bus-down states (disable kernel auto-restart functionality). (https://github.com/wpilibsuite/SystemcoreTesting/issues/163)
* USB IP Addresses & DHCP Servers changed to avoid conflict with existing devices. 172.26 and 172.27 subnets for Systemcore on Windows and Mac/Linux respectively.
* Potentially faster WiFi channel selection (tbd)
* Add timesyncd for monotonic system logging (https://github.com/wpilibsuite/SystemcoreTesting/discussions/203)
* Robot service waits for robot executable instead of crash-looping (https://github.com/wpilibsuite/SystemcoreTesting/issues/153)
* Add OSS licensing info to releases (https://github.com/wpilibsuite/SystemcoreTesting/issues/188)

### Firmware
* Auto detect different hardware variants
* Support for new beta hardware
* Add hardware version to bottom right corner of screen
* Add third spinner to represent usb connectivity to host
* Auto restart if USB connectivity is not established quickly after boot. Improvement over previous RP2350 watchdog behavior which required an initial connection. (https://github.com/wpilibsuite/SystemcoreTesting/issues/185)
* Never dim the screen if there are IMU faults (https://github.com/wpilibsuite/SystemcoreTesting/issues/172)
* RSL Faults do not trigger the red status light. The new hardware treats an unplugged RSL as a 'fault' and FTC does not currently require an RSL 

### Web Interface
* RSL Faults do not trigger the blinking red fault indicator. They are subdued within the faults dropdown.
* Remove UNII2 Channels from Wifi 5ghz channel selection

## Alpha 7 (Relase 169)

* Addresses runaway control inputs during disconnections https://github.com/wpilibsuite/SystemCoreTesting/issues/176
* Addresses systemcore user permissions issues (I2C, USB Serial, USB Devices) https://github.com/wpilibsuite/SystemCoreTesting/issues/174 https://github.com/wpilibsuite/SystemCoreTesting/issues/173
* Robot program terminated with SIGKILL after one second timeout post SIGTERM https://github.com/wpilibsuite/SystemCoreTesting/issues/168
* Release 168->169: Bump image name to limelightosr-alpha-7

## Release 167 (Unstable)

* Changes the glibc requirement from 2.38 to 2.35 to allow for module and application cross-compliation on older linux systems. Teams should continue to use Alpha 5 / Release 166
* Robot service runs as systemcore user

## Alpha 5 (Release 166)

### OS
* Fix Journal Log errors due to timezone changes as a result of DS connectivity
* Increase accuracy of can bus load calculation
* Add CAN Bus faults to faults viewer
* Fix WiFi disablement https://github.com/wpilibsuite/SystemCoreTesting/issues/112 https://github.com/wpilibsuite/SystemCoreTesting/issues/107
* Fix ssh login password expiry https://github.com/wpilibsuite/SystemCoreTesting/issues/90
* dhcpcd ignores all can interfaces https://github.com/wpilibsuite/SystemCoreTesting/issues/113
* New LED API supporting ledcount and ledoffset for increased flexibility. (requires WPILIB Alpha 2) https://github.com/wpilibsuite/SystemCoreTesting/issues/104

### Web Interface
* Add new system log viewer. View, filter, and download complete system logs from the web interface. Inspired by volunteer and team experiences at IRI. https://github.com/wpilibsuite/SystemCoreTesting/issues/88
* Add "No Faults" green checkmark to web UI header
* Styling updates
* Further reduce CPU utilization of Hardware Snapshot page https://github.com/wpilibsuite/SystemCoreTesting/issues/41
* Simplify interface configuration. Users can disable/enable Wlan0, but other controls have been disabled.

### Firmware
* Increase theoretical max LED count to 6144 (1024 unique). May be limited in a future release
* Allow digital output control while disabled https://github.com/wpilibsuite/SystemCoreTesting/issues/116

## Alpha 4 (Release 163)

### OS
* Write journal logs to disk (max 10). Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/88
* Remove /etc/timezone. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/102
* Disable green ethernet support and move ethernet irq to core 1. May address https://github.com/wpilibsuite/SystemCoreTesting/issues/94
* [WPILIB] Fix DS release display. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/93
* Add /sys/vbrownout and /sys/vrecovery (millivolts). Brownout behaviour currently zeros digital outputs and sets pwm outputs to servo neutral 1500us
* Add /io/leds bytearray for LED control. Max size 1024x3, 3 bytes per pixel, RGB
* Add "ledcount" to each io pin subtable. Max 1024 per pin, max 1024 aggregate.
* Fault report publishing for brownouts, IO/I2C, USB, RSL, Display, and IMU.:
  > /sys/faults table contains active fault flags, and /sys/faultcounts contains historical fault counts.
  > ![](https://ik.imagekit.io/llimi/controlsystem/alpha4/faultmetrics.png)
* Get duty cycle sensor period (periodget) (microseconds)
* Set pwm output period (periodset) (enumeration)

### Firmware
* PWM Input: provide period
* PWM Output: On-the-fly period adjustment. Better funcitonality overall
> Video: https://vimeo.com/1099708743?from=outro-local
* Brownout and recovery functionality. Defaults to 6750 mV brownout and 7500mV recovery
* WS2812 support on all IO pins. Up to 1024 LEDs total and per-pin
> ![](https://private-user-images.githubusercontent.com/13728935/464344632-2bd4787e-8683-42cc-9a8d-76b030a9d727.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTIwOTE4NTcsIm5iZiI6MTc1MjA5MTU1NywicGF0aCI6Ii8xMzcyODkzNS80NjQzNDQ2MzItMmJkNDc4N2UtODY4My00MmNjLTlhOGQtNzZiMDMwYTlkNzI3LmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA3MDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNzA5VDIwMDU1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg0ZTE2YTdjNjYxNjFiOTg0NDI4ZGVjN2UxNGYxMWQ0YTAyYWJjYTFlZDEwMzdkZmM2YWFjMWMzMTE5ODkwODImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.Jvr1-9LkHMe-BdOaN5FKnfFUboon5qS9sHiiNkviRnM)
* Smoother screen dim and wake-up sequences
* More sensitive tap-to-wake functionality
* Fast red LED blink during brownouts

### Web Interface 
* Display period on web interface for each pwm in/out IO pin.
* Confirm webgl availability before displaying 3D models, handle all 3D-related exceptions. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/101
* Significantly reduce CPU usage of most web interface pages. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/41
* Add fault report warning. 
  * Gray - No active faults. Faults have occured since boot
  * Blinking red - Active faults
  * Invisible - No active faults. Faults have not occured since boot
  > ![](https://ik.imagekit.io/llimi/controlsystem/alpha4/faultgray.png)
  > ![](https://ik.imagekit.io/llimi/controlsystem/alpha4/faultred.png)


## Alpha 3 Hotfix (7/2/25) (Release 162)

* Fix installation of packages larger than 50MB

## Alpha 3 (7/1/25) (Release 161)

### OS
* /usr/lib/os-release (and /etc/os-release) updated. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/85
* Allow package overwriting. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/82
* [WPILIB] Update date & time functionality. May address https://github.com/wpilibsuite/SystemCoreTesting/issues/81
* Update CAN Hearbeat

### Firmware
* Restore battery voltage measurement accuracy. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/75
* Reduce default display brightness
* Add automatic display dimming and disablement after 10 seconds of no-motion
* Add automatic display enablement after light motion such as a tap
* Display can now properly display IP Addresses with 3 digits in all octets. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/74

### Web Interface
* Add routes for all web interface views. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/72
* More obvious dropdown UI in System Tab. May address https://github.com/wpilibsuite/SystemCoreTesting/issues/65

### Other
* Remove go cache and some miscellaneous files from toolchain. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/70
* Add go compilation example to OS repo


## Alpha 2 (6/28/25) (Release 159)

### OS
* Default Wi-Fi configuration changed to 5Ghz with automatic channel selection. Likely increases boot time.
* Fix available memory estimate. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/16
* Add euler_flat, euler_landscape, euler_portrait to system NT server. Fill out legacy euler array with euler_flat values. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/26
* More reliable USB Automounting and Hotplug support. May address https://github.com/wpilibsuite/SystemCoreTesting/issues/31
* Add automatic restart to CAN Bus interfaces. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/59

### Firmware
* IMU in-motion improvements for higher accuracy during matches
* Analog Input raw readings are now integer millivolts (0 to ~3300) instead of 0 to 4096 raw adc readings. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/44
* Fix Digital Input latching HIGH in certain situations.
* Status light: Slow blink indicates a Display fault, Fast blink indicates CAN Bus fault (a CAN Bus is either unavailable or available and DOWN)
* Tweak display communications to increase reliability
* New display CAN bus health indicators. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/66
```
For each bus:
CAN Not available - Single Pixel, Flashing Red Status Light
CAN Available and DOWN - Empty Box, Flashing Red Status Light
CAN Available and UP - Blinking Box
```

### Web Interface
* Add units to plots and plot tooltips. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/16
* Fix CAN bus utilization plots. Add selected bitrate, add UP/DOWN indicator, add bus availability indicator, add FD indicator. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/18
> ![](https://ik.imagekit.io/llimi/controlsystem/alpha2/canutil.png)
* New mount orientation preview UI
> ![](https://ik.imagekit.io/llimi/controlsystem/alpha2/mountpreview.png)
* Display OS release string in web interface. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/32
> ![](https://ik.imagekit.io/llimi/controlsystem/alpha2/osrelease.png)
* IO types are now properly displayed in the web interface. More improvements to come. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/48
> ![](https://ik.imagekit.io/llimi/controlsystem/alpha2/iotypes.png)
* Add USB Drive Ejection UI. Further addresses discussion in https://github.com/wpilibsuite/SystemCoreTesting/issues/31
> ![](https://ik.imagekit.io/llimi/controlsystem/alpha2/eject.png)
* Optimize home page cold load time.
* Reduce web interface bandwidth usage. Some tabs were using over 1Mbps. The home page now uses < 0.02 Mbps, and the advanced metrics tabs should not use more than ~.2Mbps. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/45 and https://github.com/wpilibsuite/SystemCoreTesting/issues/41
* Fix network interface bandwidth measurement units in UI. Addresses https://github.com/wpilibsuite/SystemCoreTesting/issues/43
* Disk statistics page auto-refreshes once per second to better support hotplug, hotremoval, and ejection
* Fix I2C Port Order

## Release 157
* Initial Alpha Release
* Add USB automounting and hotplug support (/U, /V, etc)
* Polish web interface
* Remove hardcoded and prebaked packages.

## Release 155
* Robot service waits for all can buses to be configured (15 sec timeout)

## Release 154
* Heartbeat module filters CAN interfaces by name before latching
* Expose entire control data value via sysfs attribute
* UI System Tab cleanup
* Far more verbose logs during package installation
* Fix copy-to-clipboard button across UI
* Add OS commit hash to the bottom of the settings tab
* Fixed window titles for homepage and terminal window
* Progress on OTA procedure

## Release 150
* Update MRCComm
* Heartbeat module handles new MRCComm spec
* Heartbeat module exposes new read-only sysfs interfaces for matchdata, controldata

## Release 149
* CAN txqueuelen increased to 1000 to handle larger bursts
* CAN Buses reordered - starting from the left side of the device : can_s0, can_s1, can_s2, can_s3, can_s4
* Previous ordering: can4, can3, can2, can1, can0

## Release 147
* Add .mp4 package icon support

## Release 146
* SocketCan Timing Patch

## Release 145
* Add docker for docker-based packages (enables ROS, custom environments, etc)

## Release 144
* New A/B Partition layout. Will need some adjusting to improve flashing speeds.

## Release 140
* CI test with latest cross compilation resources

## Release 139
* Package Manager - drag-and-drop packages via home page & package manager tab
* Add examples for auto-start and click-to-start (socket-activated) packages
* Add c++ application and kernel module cross compilation examples
* Strict Wifi SSID and Password Verification
* Lock various advanced WiFi configuration options

## Release 134
* Wifi Configuration improvements

## Release 133
* Improve WiFi Configuration, especially 5GHZ configuration
* Add locator service V2 to interface with HardwareManager 0.2.0
* Add SystemCore 3D model to IMU visualizer
* Double-click IMU visualizer for full-screen visualization
* Add opkg-utils
  * opkg-build
  * opkg-buildpackage
  * etc
* Add git
* Add vim
