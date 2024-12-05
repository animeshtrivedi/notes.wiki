## Commentary on the NVMe 2.1 specification 

## Controller page sizes 
### 3.1.4.1 Offset 0h: CAP – Controller Capabilities

**Figure 36: Offset 0h: CAP – Controller Capabilities** tells about the min/max configurable page sizes. 
![image](https://github.com/user-attachments/assets/edd9b1eb-b19d-48c7-b16b-8ecf90d64749)

### 3.1.4.5 Offset 14h: CC – Controller Configuration

The host can set this a value between min and max controller capabilities. 

**Figure 41: Offset 14h: CC – Controller Configuration**

![image](https://github.com/user-attachments/assets/2f91386b-63ae-442b-bece-af99b52fdd2a)

```
sudo nvme show-regs /dev/nvme4 -H 
cap     : 3028033fff
	Controller Memory Buffer Supported (CMBS): The Controller Memory Buffer is Not Supported
	Persistent Memory Region Supported (PMRS): The Persistent Memory Region is Not Supported
	Memory Page Size Maximum         (MPSMAX): 4096 bytes
	Memory Page Size Minimum         (MPSMIN): 4096 bytes
```


## SGL requirements 

Section 2.2.4, Capsules and Data Transfer 
```
NVMe over Fabrics requires SGLs for all commands (Fabrics, Admin, and I/O). An SGL may specify the
placement of data within a capsule or the information required to transfer data using an NVMe Transport
specific data transfer mechanism (e.g., via memory transfers as in RDMA). Each NVMe Transport binding
specification defines the SGLs used by a particular NVMe Transport and any capsule SGL and data
placement restrictions.
```

Where is SGL support? In the NVMe identify command (NVMe identify command). 

![image](https://github.com/user-attachments/assets/f3ab094c-3fd4-4118-817a-12fcbccb2cf0)

**Figure 312: Identify – Identify Controller Data Structure, I/O Command Set Independent**