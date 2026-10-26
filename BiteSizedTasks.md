Here's a list of 'Bite Sized Tasks', small/medium introductory tasks for new contributors. Similar to [libvirt BiteSizedTasks](https://gitlab.com/libvirt/libvirt-wiki/-/blob/master/wiki/BiteSizedTasks.rst) and [qemu BiteSizedTasks](https://wiki.qemu.org/Contribute/BiteSizedTasks).

This covers things relevant to virt-v2v, including libguestfs.
Contact [crobinso](https://github.com/crobinso) for details about any entries here.


## v2v/libguestfs improved logging

### uninteresting guestfsd: error: messages in log output

See https://github.com/libguestfs/virt-v2v/issues/150




## libvirt vmware XML support

Here's an example libvirt commit that extends the .vmx handling: https://github.com/libvirt/libvirt/commit/7b73e681a24fb2542e135ce4df2d540f52f1bdd2

FIXME need new ideas here

## forklift-log-inspector

+ code: https://github.com/mnecas/forklift-log-inspector
+ web app: https://mnecas.github.io/forklift-log-inspector/

This is an app from the forklift/MTV team that helps make sense of virt-v2v logs.
Upload a log file from a QE filed bug and play around with it.
If there's false positives flagged for errors, consider fixing those.

FIXME need new ideas here
