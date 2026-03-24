Here's a list of 'Bite Sized Tasks', small/medium introductory tasks for new contributors. Similar to [libvirt BiteSizedTasks](https://gitlab.com/libvirt/libvirt-wiki/-/blob/master/wiki/BiteSizedTasks.rst) and [qemu BiteSizedTasks](https://wiki.qemu.org/Contribute/BiteSizedTasks).

This covers things relevant to virt-v2v, including libguestfs.
Contact [crobinso](https://github.com/crobinso) for details about any entries here.


## v2v/libguestfs improved logging

Note for these changes we may want to consider if/how this affects
mnecas' log viewer, and any mtv/forklift log parsing.

This can happen during review, rjones and crobinso can help
  + webapp: https://mnecas.github.io/forklift-log-inspector
  + code: https://github.com/mnecas/forklift-log-inspector


### `debug ()` output should have "virt-v2v: debug: " prefix
  + similar to warning () and info () implementations
  + this is in common/ code (https://github.com/libguestfs/libguestfs-common)

### `debug ()` call in `external_command ()` should have a 'running: ' prefix
  + similarly this is shared code in common/
  + example: `rm -rf` calls that are unannotated at end of virt-v2v debug output


### libguestfs: set appliance/init `PS4`

Run `guestfish -v -x ...` and every `+ ` prefixed line after `Starting /init script` is coming from `set -x` in libguestfs appliance/init.
We could improve the trace output to be more self describing by setting (untested) PS4 variable, like PS4="/init: ".
Possibly even with bash line number and/or filename support.




## libvirt vsphere support

Here's an example libvirt commit that extends the .vmx handling: https://github.com/libvirt/libvirt/commit/7b73e681a24fb2542e135ce4df2d540f52f1bdd2


### vmx: fill in XML `<nvram>` value

Same format as `<disk><source file=X>` libvirt XML output for vmware driver, so something like: `<nvram>[datastore1] dir/vmname.nvram</nvram>`

There's already example .vmx files in libvirt test suite with filled in nvram, so this could be implemented without access to vsphere server


### vmx: fill in XML `<tpm>` device

starting point would be setting up vsphere VM with vtpm device, then adding that example config to libvirt's test suite.

.vmx config is `vtpm.present=TRUE`
AFAIK vmware emulated vTPM always maps to tpm 2.0 CRB device device.
So that would would map to existing libvirt XML schema like so:

```
<domain>
  <devices>
    <tpm model='tpm-crb'>
      <backend type='emulator' version='2.0'/>
    </tpm>
  </devices>
</domain>
```





