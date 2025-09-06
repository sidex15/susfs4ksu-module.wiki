## Auto Hide default Mounts
* This will automatically add KSU's default mounts to sus_mount (e.g /system, /vendor, /product, etc.)

## Auto Hide Bind Mounts
* This will automatically add binded mounts to sus_mount (Magic mount auto sus_mount hide)

## Auto Try Umount Bind Mounts
* This will automatically add binded mounts to ksu's try_umount (Magic mount auto try_umount hide)

## Hide sus_mounts for all processes
* This toggle will affect sus_mount hiding for all processes
* Some modules may have incompatibility issues when this feature is toggled on.
* If your module needs mountinfo to be exposed when mounting, toggle this off.

## Try Umount for Zygote System Processes
* This will try_umount for all Zygote System Processes aside from the userspace apps and processes
* This could cause issues on some roms/devices, so it's better to turn off this feature if it happens

## Try Umount for Zygote Isolation service
* This will try_umount for all Zygote Isolation services aside from the userspace apps, service and processes
* This will fix the detection leak on some detectors, as normally, mounts will only hide them on non-isolated services, but the mounts are still exposed in the isolation services.