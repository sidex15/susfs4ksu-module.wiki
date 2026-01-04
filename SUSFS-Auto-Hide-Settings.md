## Auto Hide default Mounts
* This will automatically add KSU's default mounts to sus_mount (e.g /system, /vendor, /product, etc.)

## Auto Hide Bind Mounts
* This will automatically add binded mounts to sus_mount (Magic mount auto sus_mount hide)

## Auto Try Umount Bind Mounts
* This will automatically add binded mounts to ksu's try_umount (Magic mount auto try_umount hide)

## Auto Try Umount (Userspace)
* AUTO_ADD_TRY_UMOUNT_FOR_BIND_MOUNT is also causing a bit more performance overheads and still it cannot catch all the sus mounts in all situations.
* Userspace auto try_umount feature works for all sus mounts created by susfs, this is done during boot-completed.sh execution without any use of the kernel-level auto try_umount feature.
* It auto retrieves sus mounts from /proc/1/mountinfo and adds them to try_umount list.
* **There are two approaches to implement this feature:**
 1. If the susfs4ksu module has CONFIG_KSU_SUSFS_TRY_UMOUNT enabled, then we use susfs4ksu's own try_umount feature to handle the unmounting of sus mounts.
 2. If the susfs4ksu module does not have CONFIG_KSU_SUSFS_TRY_UMOUNT enabled and the KSU version is 2.0.0 or higher, then we use KSUD's try_umount feature to handle the unmounting of sus mounts.
* Note that Auto Try Umount Bind Mounts will be automatically disabled when this feature is enabled.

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