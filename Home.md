Welcome to the az-resource wiki!
<pre>
[1] How To Create a High Availability Setup with Corosync, Pacemaker, and Floating IPs on Ubuntu 14.04
https://www.digitalocean.com/community/tutorials/how-to-create-a-high-availability-setup-with-corosync-pacemaker-and-floating-ips-on-ubuntu-14-04

Corosync is an open source program that provides cluster membership and messaging capabilities, often referred to as the messaging layer, to client servers. 
Pacemaker is an open source cluster resource manager (CRM), a system that coordinates resources and services that are managed and made highly available by a cluster. In essence, 
Corosync enables servers to communicate as a cluster, while Pacemaker provides the ability to control how the cluster behaves.

</pre>
Pacemaker＋Corosyncメモ(http://www.tohoho-web.com/ex/pacemaker.html)

<table class="tb1">
 <tbody><tr><th>ツール</th><th>説明</th></tr>
 <tr><td><b>Heartbeat</b></td><td>Linux-HA グループによって提供される Linux 用のクラスタソフト。クラスタ内のノードを監視し、障害発生時に VIP などのリソースを他のノードに移動させる機能を持ちます。監視機能と、クラスタリソース管理機能(CRM)から構成されていましたが、V3 からは CRM が Pacemaker として独立しました。</td></tr>
 <tr><td><b>Corosync</b></td><td>Heartbeat と同様の監視機能を持つ OSS です。RHEL6/CentOS6 では Heartbeat＋Pacemaker が一般的でしたが、RHEL7/CentOS7 では Corosync＋Pacemaker の組み合わせがよく利用されているようです。</td></tr>
 <tr><td><b>Pacemaker</b></td><td>Heartbeat＋Pacemaner または Corosync＋Pacemaker の組み合わせで使用します。Heartbeat のクラスタリソース管理(CRM)が独立強化されたもので、Corosync など他の監視ツールから起動され、リソースの制御を行います。</td></tr>
 <tr><td><b>pcs</b></td><td>Pacemaker Configuration Tool。Corosync＋Pacemaker を操作するコマンドラインツールです。</td></tr>
</tbody></table>

■How To Create a High Availability Setup with Corosync, Pacemaker, and Floating IPs on Ubuntu 14.04
(https://www.digitalocean.com/community/tutorials/how-to-create-a-high-availability-setup-with-corosync-pacemaker-and-floating-ips-on-ubuntu-14-04)
![This diagram demonstrates the concept of the described setup](https://assets.digitalocean.com/articles/high_availability/ha-diagram-animated.gif)

■DRBD(https://www.drbd.org/en/)
DRBD (Distributed Replicated Block Device) 是 Linux 平台上的分散式储存系统。其中包含了核心模组，数个使用者空间管理程式及 shell scripts，通常用于高可用性（high availability, HA）丛集。DRBD 类似磁盘阵列的RAID 1（镜像），只不过 RAID 1 是在同一台电脑内，而 DRBD 是透过网络。
DRBD 是以 GPL2 授权散布的自由软件。
<pre>
DRBD 配置工具
drbdadm：高级管理工具，管理/etc/drbd.conf，向drbdsetup和drbdmeta发送指令。
drbdsetup：配置装载进kernel的DRBD模块，平时很少直接用。
drbdmeta：管理META数据结构，平时很少直接用。
</pre>
![drbd-cloud-page-illustration](https://www.drbd.org/images/drbd9/drbd-cloud-page-illustration.png)

■Linux 高可用（HA）集群之DRBD详解（http://freeloda.blog.51cto.com/2033581/1275384）
![](http://img1.51cto.com/attachment/201308/17/2033581_1376720329zu28.png)
![](http://img1.51cto.com/attachment/201308/17/2033581_1376720328xCCH.png)

■Network Time Protocol daemon(https://wiki.archlinux.org/index.php/Network_Time_Protocol_daemon_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))
■NFS(https://wiki.archlinux.org/index.php/NFS_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))
■Watchdog(http://pythonhosted.org/watchdog/)监控以及重启
■Clustering with DRBD, Corosync and Pacemaker(http://www.tokiwinter.com/clustering-with-drbd-corosync-and-pacemaker/)
■
■

