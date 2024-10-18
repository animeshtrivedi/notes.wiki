# NVMe notes 

Github: https://github.com/qemu/qemu/tree/master/hw/nvme 

src is in `hw/nvme/` 
  * `ctrl.c` has 9K lines of code where majority of the logic is 
  * `ns.c` namespace related concepts 
  * `nvme.h` implementation header files 
  * `subsys.c` nvme subsystem related code 

QEMU NVMe details: https://kvm-forum.qemu.org/2021/jensen-qemu-emulated-nvme.pdf  

`ctrl.c` has `static bool nvme_check_params(NvmeCtrl *n, Error **errp)` for param parsing and sanity checks for controllers 

## Where are the entry points for admin and I/O commands 

There is worker process per SQ: `ctrl.c` https://github.com/qemu/qemu/blob/master/hw/nvme/ctrl.c#L7345 
```C
static void nvme_process_sq(void *opaque)
{
    NvmeSQueue *sq = opaque;
    NvmeCtrl *n = sq->ctrl;
    NvmeCQueue *cq = n->cq[sq->cqid];

...
}
```

From this function: https://github.com/qemu/qemu/blob/master/hw/nvme/ctrl.c#L7404C3-L7405C3 
```C
status = sq->sqid ? nvme_io_cmd(n, req) :
            nvme_admin_cmd(n, req);
```


## QEMU update RUH call accounting 
https://github.com/qemu/qemu/blob/master/hw/nvme/ctrl.c#L478C1-L514C1

```C
static bool nvme_update_ruh(NvmeCtrl *n, NvmeNamespace *ns, uint16_t pid)
{
    NvmeEnduranceGroup *endgrp = ns->endgrp;
    NvmeRuHandle *ruh;
    NvmeReclaimUnit *ru;
    NvmeFdpEvent *e = NULL;
    uint16_t ph, rg, ruhid;

    if (!nvme_parse_pid(ns, pid, &ph, &rg)) {
        return false;
    }

    ruhid = ns->fdp.phs[ph];

    ruh = &endgrp->fdp.ruhs[ruhid];
    ru = &ruh->rus[rg];

    if (ru->ruamw) {
        if (log_event(ruh, FDP_EVT_RU_NOT_FULLY_WRITTEN)) {
            e = nvme_fdp_alloc_event(n, &endgrp->fdp.host_events);
            e->type = FDP_EVT_RU_NOT_FULLY_WRITTEN;
            e->flags = FDPEF_PIV | FDPEF_NSIDV | FDPEF_LV;
            e->pid = cpu_to_le16(pid);
            e->nsid = cpu_to_le32(ns->params.nsid);
            e->rgid = cpu_to_le16(rg);
            e->ruhid = cpu_to_le16(ruhid);
        }

        /* log (eventual) GC overhead of prematurely swapping the RU */
        nvme_fdp_stat_inc(&endgrp->fdp.mbmw, nvme_l2b(ns, ru->ruamw));
    }

    ru->ruamw = ruh->ruamw;

    return true;
}

```
media bytes written to reflect this `nvme_fdp_stat_inc(&endgrp->fdp.mbmw, nvme_l2b(ns, ru->ruamw));` that the old RUH will be recycled. The amount of valid data written is not taken into the account. The real device may do it better.

## FDP event processing and conditions 
https://github.com/qemu/qemu/blob/master/hw/nvme/nvme.h#L163

Follows the NVMe 2.1 specification figure 289 

```C
static const uint8_t nvme_fdp_evf_shifts[FDP_EVT_MAX] = {
    /* Host events */
    [FDP_EVT_RU_NOT_FULLY_WRITTEN]      = 0,
    [FDP_EVT_RU_ATL_EXCEEDED]           = 1,
    [FDP_EVT_CTRL_RESET_RUH]            = 2,
    [FDP_EVT_INVALID_PID]               = 3,
    /* CTRL events */
    [FDP_EVT_MEDIA_REALLOC]             = 32,
    [FDP_EVT_RUH_IMPLICIT_RU_CHANGE]    = 33,
};
```

set-feature where the `ruh->event_filter` is updated. 

```C
static uint16_t nvme_set_feature_fdp_events(NvmeCtrl *n, NvmeNamespace *ns,
                                            NvmeRequest *req)
{
    NvmeCmd *cmd = &req->cmd;
    uint32_t cdw11 = le32_to_cpu(cmd->cdw11);
    uint16_t ph = cdw11 & 0xffff;
    uint8_t noet = (cdw11 >> 16) & 0xff;
    uint16_t ret, ruhid;
    uint8_t enable = le32_to_cpu(cmd->cdw12) & 0x1;
    uint8_t event_mask = 0;
    unsigned int i;
    g_autofree uint8_t *events = g_malloc0(noet);
    NvmeRuHandle *ruh = NULL;

    assert(ns);

    if (!n->subsys || !n->subsys->endgrp.fdp.enabled) {
        return NVME_FDP_DISABLED | NVME_DNR;
    }

    if (!nvme_ph_valid(ns, ph)) {
        return NVME_INVALID_FIELD | NVME_DNR;
    }

    ruhid = ns->fdp.phs[ph];
    ruh = &n->subsys->endgrp.fdp.ruhs[ruhid];

    ret = nvme_h2c(n, events, noet, req);
    if (ret) {
        return ret;
    }

    for (i = 0; i < noet; i++) {
        event_mask |= (1 << nvme_fdp_evf_shifts[events[i]]);
    }

    if (enable) {
        ruh->event_filter |= event_mask;
    } else {
        ruh->event_filter = ruh->event_filter & ~event_mask;
    }

    return NVME_SUCCESS;
}
```

## FDP management I/O send request process 

https://github.com/qemu/qemu/blob/master/hw/nvme/ctrl.c#L4579

```C
static uint16_t nvme_io_mgmt_send(NvmeCtrl *n, NvmeRequest *req)
{
    NvmeCmd *cmd = &req->cmd;
    uint32_t cdw10 = le32_to_cpu(cmd->cdw10);
    uint8_t mo = (cdw10 & 0xff);

    switch (mo) {
    case NVME_IOMS_MO_NOP:
        return 0;
    case NVME_IOMS_MO_RUH_UPDATE:
        return nvme_io_mgmt_send_ruh_update(n, req);
    default:
        return NVME_INVALID_FIELD | NVME_DNR;
    };
}
```

`nvme_io_mgmt_send_ruh_update`:  


## io command processing path entry 
https://github.com/qemu/qemu/blob/master/hw/nvme/ctrl.c#L4595

```C
static uint16_t nvme_io_cmd(NvmeCtrl *n, NvmeRequest *req)
{
...
}
```
## FDP write logic 
`ctrl.c` 
```C
static void nvme_do_write_fdp(NvmeCtrl *n, NvmeRequest *req, uint64_t slba,
                              uint32_t nlb)
{
   if (dtype != NVME_DIRECTIVE_DATA_PLACEMENT ||
        !nvme_parse_pid(ns, pid, &ph, &rg)) {
        ph = 0;
        rg = 0;
    }
   printf(" pid is %d and ph is %d and rg %d \n", pid, ph, rg);
}
```
  * So I pass anything which is not 0x2 then it will default to (0,0) which made sense to what was happening before 
  * prints what I expects it to print with the split parsing ;) 
 
```
I am guess subsystem serial is initialized here, subsys->serial 111 
VNC server running on 127.0.0.1:5900
atr> pid is 16386 and ph is 2 (which maps to ruhid: 6) and rg 2 
atr> nlb is 8 and ru->ruamw is 196608 

atr> pid is 16386 and ph is 2 (which maps to ruhid: 6) and rg 2 
atr> nlb is 8 and ru->ruamw is 196600 

atr> pid is 255 and ph is 0 (which maps to ruhid: 4) and rg 0 
atr> nlb is 8 and ru->ruamw is 196608 
```
There seems to be some bug. The (0,0) gets updated and reflected immediately. Even though the value is updated. So I suspect may be it is then the reading the logic. 
```
./ns.c:423:            ruh->ruamw = endgrp->fdp.runs >> ns->lbaf.ds;
./ns.c:426:                ruh->rus[rg].ruamw = ruh->ruamw;
./ns.c:509:            ruh->ruamw = endgrp->fdp.runs >> ns->lbaf.ds;
./ns.c:512:                ruh->rus[rg].ruamw = ruh->ruamw;
```
Must be between these lines (grep "ruamw"). Other accesses are from the write path, that I just checked. OK, it was a bug in my code, where total_size variable was re-used between the calls.  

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