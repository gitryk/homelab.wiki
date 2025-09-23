# Overview
![Rack_Architecture](https://raw.githubusercontent.com/gitryk/homelab/main/Images/Rack.png)
&nbsp;

## Aluminum Profile Rack
|Component|Item|Remark|
|---|---|---|
|Frame|2020 Aluminum Profile||
|Outline Plate|Tinted Polycarbonate 4.5T|Smog Black|
|Door Plate|Tinted Polycarbonate 3T|Smog Black|
|Rack Rail|RackPath 16U Vertical Server Rack Rail|[Link](https://www.amazon.com/RackPath-Vertical-Server-Build-Screws/dp/B09FJQDYL1)|

&nbsp;

## 6Bay HDD Enclosure
.

&nbsp;

## HJS-480-0-24

.

&nbsp;

## Lenovo Tiny M70q Gen 3
|Component|Item|
|---|---|
|CPU|Intel i5-13600 ES3(Q1BQ)|
|RAM|DDR4-3200 32GB So-Dimm|
|OS|Proxmox VE 9.0|
|SSD/OS|Samsung PM961 NVMe 120GB|
|SSD/Data|Micron MX500 SATA 1TB|

**Proxmox VE Server**

&nbsp;

## Lenovo Tiny M720q (Worker)
|Component|Item|
|---|---|
|CPU|Intel i7-8700 ES(QN8H)|
|RAM|DDR4-3200 16GB So-Dimm|
|OS|Talos Linux v1.10|
|SSD/OS|Samsung PM961 NVMe 120GB|
|SSD/Data|Intel DC S3500 SATA 480GB|

**Kubernetes Cluster For Worker-Node(For Prod)** / Running on 3 units.

&nbsp;

## Lenovo Tiny M720q (NAS)
|Component|Item|
|---|---|
|CPU|Intel i7-8700T ES(QN8J)|
|RAM|DDR4-3200 16GB So-Dimm|
|OS|TrueNAS Scale 25.04.1|
|HBA|LSI SAS 9300-8e + Custom Cooler|
|SSD/OS|SK Hynix BC501A NVMe 120GB|
|SSD/Cache|Intel Optane Memory M10 64GB |

**NAS** / For NFS, iSCSI, S3 Compatible

&nbsp;

## Radxa X4
|Component|Item|
|---|---|
|CPU|Intel Core N100|
|RAM|LPDDR5-4800 4GB|
|OS|Talos Linux v1.10|
|SSD/OS|SK Hynix BC501A NVMe 128GB|

**Kubernetes Cluster For Control-Plane** / Running on 3 units.

&nbsp;

## keepLink 10-Port PoE Switch
[Spec]

&nbsp;