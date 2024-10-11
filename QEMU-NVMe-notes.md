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

## All NVMe controllers are meant to have the same `serial` within a single subsystem 
What is the role of serial here with NVMe controller anyways? 
https://github.com/qemu/qemu/blob/master/hw/nvme/subsys.c#L86
```C
    if (!subsys->serial) {
        subsys->serial = g_strdup(n->params.serial);
    } else if (strcmp(subsys->serial, n->params.serial)) {
        error_setg(errp, "invalid controller serial");
        return -1;
    }
```
The first controller sets the serial property, and then the second one must match it. What is the role of the serial? it is not used or checked anywhere 

```bash 
./nvme.h:104:    char        *serial;
./nvme.h:520:    char     *serial;
./ctrl.c:30: *      -device nvme,serial=<serial>,id=<bus_name>, \
./ctrl.c:7803:    if (!params->serial) {
./ctrl.c:7804:        error_setg(errp, "serial property not set");
./ctrl.c:8182:                 "nqn.2019-08.org.qemu:%s", n->params.serial);   <-- this generate subsys ID
./ctrl.c:8200:    strpadcpy((char *)id->sn, sizeof(id->sn), n->params.serial, ' ');
./ctrl.c:8348:         * Set PF's serial value to a new string memory to prevent 'serial'
./ctrl.c:8351:        n->params.serial = g_strdup(pn->params.serial);
./ctrl.c:8428:    DEFINE_PROP_STRING("serial", NvmeCtrl, params.serial),
./subsys.c:84:    if (!subsys->serial) {
./subsys.c:85:        subsys->serial = g_strdup(n->params.serial);
./subsys.c:86:    } else if (strcmp(subsys->serial, n->params.serial)) {
./subsys.c:87:        printf("invalid controller serial subsys->serial %s n->params.serial %s \n", subsys->serial, n->params.serial);
./subsys.c:88:        error_setg(errp, "invalid controller serial");
```