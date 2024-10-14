# Code commentary on `nvme-cli` 
  * https://github.com/linux-nvme/nvme-cli 
  * nvme: https://github.com/linux-nvme/nvme-cli/blob/master/nvme.c  
  * FDP, https://github.com/linux-nvme/nvme-cli/tree/master/plugins/fdp 

## where is I/O send management 
https://github.com/linux-nvme/nvme-cli/blob/master/nvme.c#L2068

```C
static int io_mgmt_send(int argc, char **argv, struct command *cmd, struct plugin *plugin)
{
}
```
In the specification there is only one `send` and `recv` for FDP. (`7.4` and `7.3`). 

https://github.com/linux-nvme/nvme-cli/blob/master/plugins/fdp/fdp.c#L444 
```C
static int fdp_set_events(int argc, char **argv, struct command *cmd, struct plugin *plugin)
{
}
```

## 
