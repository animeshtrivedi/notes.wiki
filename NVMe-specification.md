## Commentary on the NVMe 2.1 specification 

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