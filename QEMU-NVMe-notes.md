# NVMe notes 

Github: https://github.com/qemu/qemu/tree/master/hw/nvme 

src is in `hw/nvme/` 
  * `ctrl.c` has 9K lines of code where majority of the logic is 
  * `ns.c` namespace related concepts 
  * `nvme.h` implementation header files 
  * `subsys.c` nvme subsystem related code 

QEMU NVMe details: https://kvm-forum.qemu.org/2021/jensen-qemu-emulated-nvme.pdf  

`ctrl.c` has `static bool nvme_check_params(NvmeCtrl *n, Error **errp)` for param parsing and sanity checks for controllers 

## How does the subsystem gets the nqn from the id when id is not an official parameter? 
https://github.com/qemu/qemu/blob/master/hw/nvme/subsys.c#L210
```C
static bool nvme_subsys_setup(NvmeSubsystem *subsys, Error **errp)
{
    const char *nqn = subsys->params.nqn ?
        subsys->params.nqn : subsys->parent_obj.id;
///
}
```