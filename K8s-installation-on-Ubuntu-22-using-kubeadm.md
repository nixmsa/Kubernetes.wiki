<pre>
     ┌────────────────────────────────────────────────────────────────────┐
     │                • MobaXterm Personal Edition v22.0 •                │
     │              (X server, SSH client and network tools)              │
     │                                                                    │
     │ ➤ Your computer drives are accessible through the /drives path     │
     │ ➤ Your DISPLAY is set to 192.168.0.52:0.0                          │
     │ ➤ When using SSH, your remote DISPLAY is automatically forwarded   │
     │ ➤ Each command status is specified by a special symbol (✔ or ✘)    │
     │                                                                    │
     │ • Important:                                                       │
     │ This is MobaXterm Personal Edition. The Professional edition       │
     │ allows you to customize MobaXterm for your company: you can add    │
     │ your own logo, your parameters, your welcome message and generate  │
     │ either an MSI installation package or a portable executable.       │
     │ We can also modify MobaXterm or develop the plugins you need.      │
     │ For more information: https://mobaxterm.mobatek.net/download.html  │
     └────────────────────────────────────────────────────────────────────┘

  21/12/2022   10:37.14   /home/mobaxterm  ssh root@192.168.0.25
root@192.168.0.25's password:
root@192.168.0.25's password:



  21/12/2022   10:37.43   /home/mobaxterm  ssh mahsan@192.168.0.25
mahsan@192.168.0.25's password:
Welcome to Ubuntu 22.04.1 LTS (GNU/Linux 5.15.0-46-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Wed Dec 21 06:37:52 PM UTC 2022

  System load:             0.1259765625
  Usage of /:              14.8% of 47.93GB
  Memory usage:            11%
  Swap usage:              0%
  Processes:               127
  Users logged in:         1
  IPv4 address for enp0s3: 192.168.0.25
  IPv6 address for enp0s3: fd00:a84e:3f64:bab2:a00:27ff:fe0f:1efc


125 updates can be applied immediately.
68 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable


Last login: Wed Dec 21 18:36:46 2022
mahsan@ctrl:~$ cat /etc/hosts
127.0.0.1 localhost
127.0.1.1 k8s

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

192.168.0.25 ctrl.srv.world
192.168.0.71 snode01.srv.world
192.168.0.72 snode02.srv.world
mahsan@ctrl:~$ ping snode01.srv.world
PING snode01.srv.world (192.168.0.71) 56(84) bytes of data.
64 bytes from snode01.srv.world (192.168.0.71): icmp_seq=1 ttl=64 time=0.542 ms
64 bytes from snode01.srv.world (192.168.0.71): icmp_seq=2 ttl=64 time=0.716 ms

--- snode01.srv.world ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1033ms
rtt min/avg/max/mdev = 0.542/0.629/0.716/0.087 ms
mahsan@ctrl:~$ ssh snode01.srv.world hostname
snode01.srv.world
mahsan@ctrl:~$ cat /etc/fstab
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/ubuntu-vg/ubuntu-lv during curtin installation
/dev/disk/by-id/dm-uuid-LVM-yDc5ka8CGPeMz7JHIKqPe3PWpUQjwmmoO5z8XLBJrbxL9QaPNWyrCfrxG2vhZ23H / ext4 defaults 0 1
# /boot was on /dev/sda2 during curtin installation
/dev/disk/by-uuid/3d9a2e90-9187-4ff9-9b5b-159f50edb0e1 /boot ext4 defaults 0 1
/swap.img       none    swap    sw      0       0
mahsan@ctrl:~$ cat /etc/hosts
127.0.0.1 localhost
127.0.1.1 k8s

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

192.168.0.25 ctrl.srv.world
192.168.0.71 snode01.srv.world
192.168.0.72 snode02.srv.world
mahsan@ctrl:~$ sudo -i
[sudo] password for mahsan:
root@ctrl:~# vim /etc/sudoers
root@ctrl:~# sudo swapoff -a
/etc/sudoers:45:7: syntax error
mahsan=(ALL) NOPASSWD:ALL
      ^
root@ctrl:~# sudo swapoff -a
/etc/sudoers:45:7: syntax error
mahsan=(ALL) NOPASSWD:ALL
      ^
root@ctrl:~# vim /etc/sudoers
root@ctrl:~# sudo swapoff -a
root@ctrl:~# sudo swapoff -asudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
root@ctrl:~# sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
root@ctrl:~# vim /etc/fstab
root@ctrl:~# tee /etc/modules-load.d/containerd.conf <<EOF
overlay
br_netfilter
EOF
overlay
br_netfilter
root@ctrl:~# sudo modprobe overlay
root@ctrl:~# sudo modprobe br_netfilter
root@ctrl:~# sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
root@ctrl:~# sudo sysctl --system
* Applying /etc/sysctl.d/10-console-messages.conf ...
kernel.printk = 4 4 1 7
* Applying /etc/sysctl.d/10-ipv6-privacy.conf ...
net.ipv6.conf.all.use_tempaddr = 2
net.ipv6.conf.default.use_tempaddr = 2
* Applying /etc/sysctl.d/10-kernel-hardening.conf ...
kernel.kptr_restrict = 1
* Applying /etc/sysctl.d/10-magic-sysrq.conf ...
kernel.sysrq = 176
* Applying /etc/sysctl.d/10-network-security.conf ...
net.ipv4.conf.default.rp_filter = 2
net.ipv4.conf.all.rp_filter = 2
* Applying /etc/sysctl.d/10-ptrace.conf ...
kernel.yama.ptrace_scope = 1
* Applying /etc/sysctl.d/10-zeropage.conf ...
vm.mmap_min_addr = 65536
* Applying /usr/lib/sysctl.d/50-default.conf ...
kernel.core_uses_pid = 1
net.ipv4.conf.default.rp_filter = 2
net.ipv4.conf.default.accept_source_route = 0
sysctl: setting key "net.ipv4.conf.all.accept_source_route": Invalid argument
net.ipv4.conf.default.promote_secondaries = 1
sysctl: setting key "net.ipv4.conf.all.promote_secondaries": Invalid argument
net.ipv4.ping_group_range = 0 2147483647
net.core.default_qdisc = fq_codel
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
fs.protected_regular = 1
fs.protected_fifos = 1
* Applying /usr/lib/sysctl.d/50-pid-max.conf ...
kernel.pid_max = 4194304
* Applying /usr/lib/sysctl.d/99-protect-links.conf ...
fs.protected_fifos = 1
fs.protected_hardlinks = 1
fs.protected_regular = 2
fs.protected_symlinks = 1
* Applying /etc/sysctl.d/99-sysctl.conf ...
* Applying /etc/sysctl.d/kubernetes.conf ...
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
* Applying /etc/sysctl.conf ...
root@ctrl:~# sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libcurl4 python3-software-properties
The following NEW packages will be installed:
  apt-transport-https gnupg2
The following packages will be upgraded:
  ca-certificates curl libcurl4 python3-software-properties software-properties-common
5 upgraded, 2 newly installed, 0 to remove and 113 not upgraded.
Need to get 49.9 kB/678 kB of archives.
After this operation, 213 kB of additional disk space will be used.
Get:1 http://ca.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 apt-transport-https all 2.4.8 [1,506 B]
Get:2 http://ca.archive.ubuntu.com/ubuntu jammy-updates/main amd64 software-properties-common all 0.99.22.3 [14.1 kB]
Get:3 http://ca.archive.ubuntu.com/ubuntu jammy-updates/main amd64 python3-software-properties all 0.99.22.3 [28.8 kB]
Get:4 http://ca.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 gnupg2 all 2.2.27-3ubuntu2.1 [5,548 B]
Fetched 49.9 kB in 1s (72.1 kB/s)
Preconfiguring packages ...
(Reading database ... 73328 files and directories currently installed.)
Preparing to unpack .../0-ca-certificates_20211016ubuntu0.22.04.1_all.deb ...
Unpacking ca-certificates (20211016ubuntu0.22.04.1) over (20211016) ...
Selecting previously unselected package apt-transport-https.
Preparing to unpack .../1-apt-transport-https_2.4.8_all.deb ...
Unpacking apt-transport-https (2.4.8) ...
Preparing to unpack .../2-curl_7.81.0-1ubuntu1.6_amd64.deb ...
Unpacking curl (7.81.0-1ubuntu1.6) over (7.81.0-1ubuntu1.3) ...
Preparing to unpack .../3-libcurl4_7.81.0-1ubuntu1.6_amd64.deb ...
Unpacking libcurl4:amd64 (7.81.0-1ubuntu1.6) over (7.81.0-1ubuntu1.3) ...
Preparing to unpack .../4-software-properties-common_0.99.22.3_all.deb ...
Unpacking software-properties-common (0.99.22.3) over (0.99.22.2) ...
Preparing to unpack .../5-python3-software-properties_0.99.22.3_all.deb ...
Unpacking python3-software-properties (0.99.22.3) over (0.99.22.2) ...
Selecting previously unselected package gnupg2.
Preparing to unpack .../6-gnupg2_2.2.27-3ubuntu2.1_all.deb ...
Unpacking gnupg2 (2.2.27-3ubuntu2.1) ...
Setting up gnupg2 (2.2.27-3ubuntu2.1) ...
Setting up apt-transport-https (2.4.8) ...
Setting up ca-certificates (20211016ubuntu0.22.04.1) ...
Updating certificates in /etc/ssl/certs...
rehash: warning: skipping ca-certificates.crt,it does not contain exactly one certificate or CRL
0 added, 3 removed; done.
Setting up python3-software-properties (0.99.22.3) ...
Setting up libcurl4:amd64 (7.81.0-1ubuntu1.6) ...
Setting up curl (7.81.0-1ubuntu1.6) ...
Setting up software-properties-common (0.99.22.3) ...
Processing triggers for libc-bin (2.35-0ubuntu3.1) ...
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for dbus (1.12.20-2ubuntu4) ...
Processing triggers for ca-certificates (20211016ubuntu0.22.04.1) ...
Updating certificates in /etc/ssl/certs...
0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@ctrl:~# sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/docker.gpg
root@ctrl:~# sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
Repository: 'deb [arch=amd64] https://download.docker.com/linux/ubuntu jammy stable'
Description:
Archive for codename: jammy components: stable
More info: https://download.docker.com/linux/ubuntu
Adding repository.
Press [ENTER] to continue or Ctrl-c to cancel.
Adding deb entry to /etc/apt/sources.list.d/archive_uri-https_download_docker_com_linux_ubuntu-jammy.list
Adding disabled deb-src entry to /etc/apt/sources.list.d/archive_uri-https_download_docker_com_linux_ubuntu-jammy.list
Get:1 https://download.docker.com/linux/ubuntu jammy InRelease [48.9 kB]
Hit:2 http://ca.archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://ca.archive.ubuntu.com/ubuntu jammy-updates InRelease [114 kB]
Get:4 https://download.docker.com/linux/ubuntu jammy/stable amd64 Packages [11.1 kB]
Get:5 http://ca.archive.ubuntu.com/ubuntu jammy-backports InRelease [99.8 kB]
Get:6 http://ca.archive.ubuntu.com/ubuntu jammy-security InRelease [110 kB]
Fetched 384 kB in 1s (340 kB/s)
Reading package lists... Done
root@ctrl:~# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:0f:1e:fc brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.25/24 brd 192.168.0.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fd00:a84e:3f64:bab2:a00:27ff:fe0f:1efc/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 535425sec preferred_lft 401568sec
    inet6 fe80::a00:27ff:fe0f:1efc/64 scope link
       valid_lft forever preferred_lft forever
root@ctrl:~# sudo apt update
Hit:1 http://ca.archive.ubuntu.com/ubuntu jammy InRelease
Hit:2 https://download.docker.com/linux/ubuntu jammy InRelease
Hit:3 http://ca.archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:4 http://ca.archive.ubuntu.com/ubuntu jammy-backports InRelease
Hit:5 http://ca.archive.ubuntu.com/ubuntu jammy-security InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
113 packages can be upgraded. Run 'apt list --upgradable' to see them.
root@ctrl:~# sudo apt install -y containerd.io
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  containerd.io
0 upgraded, 1 newly installed, 0 to remove and 113 not upgraded.
Need to get 27.7 MB of archives.
After this operation, 114 MB of additional disk space will be used.
Get:1 https://download.docker.com/linux/ubuntu jammy/stable amd64 containerd.io amd64 1.6.14-1 [27.7 MB]
Fetched 27.7 MB in 3s (8,213 kB/s)
Selecting previously unselected package containerd.io.
(Reading database ... 73335 files and directories currently installed.)
Preparing to unpack .../containerd.io_1.6.14-1_amd64.deb ...
Unpacking containerd.io (1.6.14-1) ...
Setting up containerd.io (1.6.14-1) ...
Created symlink /etc/systemd/system/multi-user.target.wants/containerd.service → /lib/systemd/system/containerd.service.
Processing triggers for man-db (2.10.2-1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@ctrl:~# containerd config default | sudo tee /etc/containerd/config.toml >/dev/null 2>&1
root@ctrl:~# sudo sed -i 's/SystemdCgroup \= false/SystemdCgroup \= true/g' /etc/containerd/config.toml
root@ctrl:~# sudo systemctl restart containerd
root@ctrl:~# sudo systemctl enable containerd
root@ctrl:~# curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
Warning: apt-key is deprecated. Manage keyring files in trusted.gpg.d instead (see apt-key(8)).
OK
root@ctrl:~# sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"
Repository: 'deb http://apt.kubernetes.io/ kubernetes-xenial main'
Description:
Archive for codename: kubernetes-xenial components: main
More info: http://apt.kubernetes.io/
Adding repository.
Press [ENTER] to continue or Ctrl-c to cancel.
Adding deb entry to /etc/apt/sources.list.d/archive_uri-http_apt_kubernetes_io_-jammy.list
Adding disabled deb-src entry to /etc/apt/sources.list.d/archive_uri-http_apt_kubernetes_io_-jammy.list
Hit:1 https://download.docker.com/linux/ubuntu jammy InRelease
Get:2 https://packages.cloud.google.com/apt kubernetes-xenial InRelease [9,383 B]
Get:3 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 Packages [62.2 kB]
Hit:4 http://ca.archive.ubuntu.com/ubuntu jammy InRelease
Hit:5 http://ca.archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:6 http://ca.archive.ubuntu.com/ubuntu jammy-backports InRelease
Hit:7 http://ca.archive.ubuntu.com/ubuntu jammy-security InRelease
Fetched 71.6 kB in 6s (12.0 kB/s)
Reading package lists... Done
W: http://apt.kubernetes.io/dists/kubernetes-xenial/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
root@ctrl:~# sudo apt update
Hit:1 https://download.docker.com/linux/ubuntu jammy InRelease
Hit:2 http://ca.archive.ubuntu.com/ubuntu jammy InRelease
Hit:4 http://ca.archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:5 http://ca.archive.ubuntu.com/ubuntu jammy-backports InRelease
Hit:6 http://ca.archive.ubuntu.com/ubuntu jammy-security InRelease
Get:3 https://packages.cloud.google.com/apt kubernetes-xenial InRelease [9,383 B]
Fetched 9,383 B in 1s (11.3 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
113 packages can be upgraded. Run 'apt list --upgradable' to see them.
W: http://apt.kubernetes.io/dists/kubernetes-xenial/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
root@ctrl:~# sudo apt install -y kubelet kubeadm kubectl
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  conntrack cri-tools ebtables kubernetes-cni socat
The following NEW packages will be installed:
  conntrack cri-tools ebtables kubeadm kubectl kubelet kubernetes-cni socat
0 upgraded, 8 newly installed, 0 to remove and 113 not upgraded.
Need to get 83.7 MB of archives.
After this operation, 340 MB of additional disk space will be used.
Get:2 http://ca.archive.ubuntu.com/ubuntu jammy/main amd64 conntrack amd64 1:1.4.6-2build2 [33.5 kB]
Get:6 http://ca.archive.ubuntu.com/ubuntu jammy/main amd64 ebtables amd64 2.0.11-4build2 [84.9 kB]
Get:1 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 cri-tools amd64 1.25.0-00 [17.9 MB]
Get:8 http://ca.archive.ubuntu.com/ubuntu jammy/main amd64 socat amd64 1.7.4.1-3ubuntu4 [349 kB]
Get:3 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubernetes-cni amd64 1.1.1-00 [25.0 MB]
Get:4 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubelet amd64 1.26.0-00 [20.5 MB]
Get:5 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubectl amd64 1.26.0-00 [10.1 MB]
Get:7 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubeadm amd64 1.26.0-00 [9,730 kB]
Fetched 83.7 MB in 9s (8,955 kB/s)
Selecting previously unselected package conntrack.
(Reading database ... 73351 files and directories currently installed.)
Preparing to unpack .../0-conntrack_1%3a1.4.6-2build2_amd64.deb ...
Unpacking conntrack (1:1.4.6-2build2) ...
Selecting previously unselected package cri-tools.
Preparing to unpack .../1-cri-tools_1.25.0-00_amd64.deb ...
Unpacking cri-tools (1.25.0-00) ...
Selecting previously unselected package ebtables.
Preparing to unpack .../2-ebtables_2.0.11-4build2_amd64.deb ...
Unpacking ebtables (2.0.11-4build2) ...
Selecting previously unselected package kubernetes-cni.
Preparing to unpack .../3-kubernetes-cni_1.1.1-00_amd64.deb ...
Unpacking kubernetes-cni (1.1.1-00) ...
Selecting previously unselected package socat.
Preparing to unpack .../4-socat_1.7.4.1-3ubuntu4_amd64.deb ...
Unpacking socat (1.7.4.1-3ubuntu4) ...
Selecting previously unselected package kubelet.
Preparing to unpack .../5-kubelet_1.26.0-00_amd64.deb ...
Unpacking kubelet (1.26.0-00) ...
Selecting previously unselected package kubectl.
Preparing to unpack .../6-kubectl_1.26.0-00_amd64.deb ...
Unpacking kubectl (1.26.0-00) ...
Selecting previously unselected package kubeadm.
Preparing to unpack .../7-kubeadm_1.26.0-00_amd64.deb ...
Unpacking kubeadm (1.26.0-00) ...
Setting up conntrack (1:1.4.6-2build2) ...
Setting up kubectl (1.26.0-00) ...
Setting up ebtables (2.0.11-4build2) ...
Setting up socat (1.7.4.1-3ubuntu4) ...
Setting up cri-tools (1.25.0-00) ...
Setting up kubernetes-cni (1.1.1-00) ...
Setting up kubelet (1.26.0-00) ...
Created symlink /etc/systemd/system/multi-user.target.wants/kubelet.service → /lib/systemd/system/kubelet.service.
Setting up kubeadm (1.26.0-00) ...
Processing triggers for man-db (2.10.2-1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@ctrl:~# sudo apt-mark hold kubelet kubeadm kubectl
kubelet set on hold.
kubeadm set on hold.
kubectl set on hold.
root@ctrl:~# ctrl.srv.world
root@ctrl:~# sudo kubeadm init --control-plane-endpoint=ctrl.srv.world
[init] Using Kubernetes version: v1.26.0
[preflight] Running pre-flight checks
[preflight] Pulling images required for setting up a Kubernetes cluster
[preflight] This might take a minute or two, depending on the speed of your internet connection
[preflight] You can also perform this action in beforehand using 'kubeadm config images pull'
[certs] Using certificateDir folder "/etc/kubernetes/pki"
[certs] Generating "ca" certificate and key
[certs] Generating "apiserver" certificate and key
[certs] apiserver serving cert is signed for DNS names [ctrl.srv.world kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local] and IPs [10.96.0.1 192.168.0.25]
[certs] Generating "apiserver-kubelet-client" certificate and key
[certs] Generating "front-proxy-ca" certificate and key
[certs] Generating "front-proxy-client" certificate and key
[certs] Generating "etcd/ca" certificate and key
[certs] Generating "etcd/server" certificate and key
[certs] etcd/server serving cert is signed for DNS names [ctrl.srv.world localhost] and IPs [192.168.0.25 127.0.0.1 ::1]
[certs] Generating "etcd/peer" certificate and key
[certs] etcd/peer serving cert is signed for DNS names [ctrl.srv.world localhost] and IPs [192.168.0.25 127.0.0.1 ::1]
[certs] Generating "etcd/healthcheck-client" certificate and key
[certs] Generating "apiserver-etcd-client" certificate and key
[certs] Generating "sa" key and public key
[kubeconfig] Using kubeconfig folder "/etc/kubernetes"
[kubeconfig] Writing "admin.conf" kubeconfig file
[kubeconfig] Writing "kubelet.conf" kubeconfig file
[kubeconfig] Writing "controller-manager.conf" kubeconfig file
[kubeconfig] Writing "scheduler.conf" kubeconfig file
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Starting the kubelet
[control-plane] Using manifest folder "/etc/kubernetes/manifests"
[control-plane] Creating static Pod manifest for "kube-apiserver"
[control-plane] Creating static Pod manifest for "kube-controller-manager"
[control-plane] Creating static Pod manifest for "kube-scheduler"
[etcd] Creating static Pod manifest for local etcd in "/etc/kubernetes/manifests"
[wait-control-plane] Waiting for the kubelet to boot up the control plane as static Pods from directory "/etc/kubernetes/manifests". This can take up to 4m0s
[apiclient] All control plane components are healthy after 9.011466 seconds
[upload-config] Storing the configuration used in ConfigMap "kubeadm-config" in the "kube-system" Namespace
[kubelet] Creating a ConfigMap "kubelet-config" in namespace kube-system with the configuration for the kubelets in the cluster
[upload-certs] Skipping phase. Please see --upload-certs
[mark-control-plane] Marking the node ctrl.srv.world as control-plane by adding the labels: [node-role.kubernetes.io/control-plane node.kubernetes.io/exclude-from-external-load-balancers]
[mark-control-plane] Marking the node ctrl.srv.world as control-plane by adding the taints [node-role.kubernetes.io/control-plane:NoSchedule]
[bootstrap-token] Using token: wj4pzt.q33s6sgpo2ugtni4
[bootstrap-token] Configuring bootstrap tokens, cluster-info ConfigMap, RBAC Roles
[bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to get nodes
[bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to post CSRs in order for nodes to get long term certificate credentials
[bootstrap-token] Configured RBAC rules to allow the csrapprover controller automatically approve CSRs from a Node Bootstrap Token
[bootstrap-token] Configured RBAC rules to allow certificate rotation for all node client certificates in the cluster
[bootstrap-token] Creating the "cluster-info" ConfigMap in the "kube-public" namespace
[kubelet-finalize] Updating "/etc/kubernetes/kubelet.conf" to point to a rotatable kubelet client certificate and key
[addons] Applied essential addon: CoreDNS
[addons] Applied essential addon: kube-proxy

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

You can now join any number of control-plane nodes by copying certificate authorities
and service account keys on each node and then running the following as root:

  kubeadm join ctrl.srv.world:6443 --token wj4pzt.q33s6sgpo2ugtni4 \
        --discovery-token-ca-cert-hash sha256:b492cf92560994fb58a733938fb55580993e321635f7b478f09f971aed1fcd44 \
        --control-plane

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join ctrl.srv.world:6443 --token wj4pzt.q33s6sgpo2ugtni4 \
        --discovery-token-ca-cert-hash sha256:b492cf92560994fb58a733938fb55580993e321635f7b478f09f971aed1fcd44
root@ctrl:~# vim k8s.txt
root@ctrl:~# su - mahsan
mahsan@ctrl:~$ mkdir -p $HOME/.kube
mahsan@ctrl:~$  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
[sudo] password for mahsan:
mahsan@ctrl:~$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
mahsan@ctrl:~$ 'kubectl get nodes'
kubectl get nodes: command not found
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   6m47s   v1.26.0
snode01.srv.world   NotReady   <none>          22s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   6m50s   v1.26.0
snode01.srv.world   NotReady   <none>          25s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   6m52s   v1.26.0
snode01.srv.world   NotReady   <none>          27s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   6m53s   v1.26.0
snode01.srv.world   NotReady   <none>          28s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   6m54s   v1.26.0
snode01.srv.world   NotReady   <none>          29s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   6m55s   v1.26.0
snode01.srv.world   NotReady   <none>          30s     v1.26.0
mahsan@ctrl:~$
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   9m30s   v1.26.0
snode01.srv.world   NotReady   <none>          3m5s    v1.26.0
snode02.srv.world   NotReady   <none>          52s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   9m32s   v1.26.0
snode01.srv.world   NotReady   <none>          3m7s    v1.26.0
snode02.srv.world   NotReady   <none>          54s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   9m33s   v1.26.0
snode01.srv.world   NotReady   <none>          3m8s    v1.26.0
snode02.srv.world   NotReady   <none>          55s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   9m33s   v1.26.0
snode01.srv.world   NotReady   <none>          3m8s    v1.26.0
snode02.srv.world   NotReady   <none>          55s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   9m34s   v1.26.0
snode01.srv.world   NotReady   <none>          3m9s    v1.26.0
snode02.srv.world   NotReady   <none>          56s     v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   10m     v1.26.0
snode01.srv.world   NotReady   <none>          3m48s   v1.26.0
snode02.srv.world   NotReady   <none>          95s     v1.26.0
mahsan@ctrl:~$ curl https://projectcalico.docs.tigera.io/manifests/calico.yaml -O
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  229k  100  229k    0     0   439k      0 --:--:-- --:--:-- --:--:--  439k
mahsan@ctrl:~$ ll
total 280
drwxr-x--- 5 mahsan mahsan   4096 Dec 21 19:28 ./
drwxr-xr-x 3 root   root     4096 Aug 20 18:55 ../
-rw-rw-r-- 1 mahsan mahsan    167 Dec 21 02:24 1
-rw------- 1 mahsan mahsan   1121 Dec 21 04:57 .bash_history
-rw-r--r-- 1 mahsan mahsan    220 Jan  6  2022 .bash_logout
-rw-r--r-- 1 mahsan mahsan   3771 Jan  6  2022 .bashrc
drwx------ 2 mahsan mahsan   4096 Aug 20 18:55 .cache/
-rw-rw-r-- 1 mahsan mahsan 235192 Dec 21 19:28 calico.yaml
drwxrwxr-x 3 mahsan mahsan   4096 Dec 21 19:25 .kube/
-rw-r--r-- 1 mahsan mahsan    807 Jan  6  2022 .profile
drwx------ 2 mahsan mahsan   4096 Dec 21 04:57 .ssh/
-rw-r--r-- 1 mahsan mahsan      0 Aug 20 18:58 .sudo_as_admin_successful
-rw------- 1 mahsan mahsan   3700 Dec 21 02:24 .viminfo
-rw------- 1 mahsan mahsan    207 Dec 21 18:37 .Xauthority
mahsan@ctrl:~$ kubectl apply -f calico.yaml
poddisruptionbudget.policy/calico-kube-controllers created
serviceaccount/calico-kube-controllers created
serviceaccount/calico-node created
configmap/calico-config created
customresourcedefinition.apiextensions.k8s.io/bgpconfigurations.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/bgppeers.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/blockaffinities.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/caliconodestatuses.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/clusterinformations.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/felixconfigurations.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/globalnetworkpolicies.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/globalnetworksets.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/hostendpoints.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/ipamblocks.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/ipamconfigs.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/ipamhandles.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/ippools.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/ipreservations.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/kubecontrollersconfigurations.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/networkpolicies.crd.projectcalico.org created
customresourcedefinition.apiextensions.k8s.io/networksets.crd.projectcalico.org created
clusterrole.rbac.authorization.k8s.io/calico-kube-controllers created
clusterrole.rbac.authorization.k8s.io/calico-node created
clusterrolebinding.rbac.authorization.k8s.io/calico-kube-controllers created
clusterrolebinding.rbac.authorization.k8s.io/calico-node created
daemonset.apps/calico-node created
deployment.apps/calico-kube-controllers created
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE    VERSION
ctrl.srv.world      NotReady   control-plane   10m    v1.26.0
snode01.srv.world   NotReady   <none>          4m9s   v1.26.0
snode02.srv.world   NotReady   <none>          116s   v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   10m     v1.26.0
snode01.srv.world   NotReady   <none>          4m11s   v1.26.0
snode02.srv.world   NotReady   <none>          118s    v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   10m     v1.26.0
snode01.srv.world   NotReady   <none>          4m12s   v1.26.0
snode02.srv.world   NotReady   <none>          119s    v1.26.0
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS     ROLES           AGE     VERSION
ctrl.srv.world      NotReady   control-plane   10m     v1.26.0
snode01.srv.world   NotReady   <none>          4m13s   v1.26.0
snode02.srv.world   NotReady   <none>          2m      v1.26.0
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS     RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     Pending    0          21s
calico-node-s6hct                         0/1     Init:0/3   0          21s
calico-node-sqgdz                         0/1     Init:0/3   0          21s
calico-node-vlrvf                         0/1     Init:0/3   0          21s
coredns-787d4945fb-bsj9h                  0/1     Pending    0          10m
coredns-787d4945fb-npktq                  0/1     Pending    0          10m
etcd-ctrl.srv.world                       1/1     Running    0          10m
kube-apiserver-ctrl.srv.world             1/1     Running    0          10m
kube-controller-manager-ctrl.srv.world    1/1     Running    0          10m
kube-proxy-6f6nm                          1/1     Running    0          4m26s
kube-proxy-gkt8j                          1/1     Running    0          10m
kube-proxy-gzwtt                          1/1     Running    0          2m13s
kube-scheduler-ctrl.srv.world             1/1     Running    0          10m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS     RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     Pending    0          26s
calico-node-s6hct                         0/1     Init:0/3   0          26s
calico-node-sqgdz                         0/1     Init:1/3   0          26s
calico-node-vlrvf                         0/1     Init:0/3   0          26s
coredns-787d4945fb-bsj9h                  0/1     Pending    0          10m
coredns-787d4945fb-npktq                  0/1     Pending    0          10m
etcd-ctrl.srv.world                       1/1     Running    0          10m
kube-apiserver-ctrl.srv.world             1/1     Running    0          10m
kube-controller-manager-ctrl.srv.world    1/1     Running    0          10m
kube-proxy-6f6nm                          1/1     Running    0          4m31s
kube-proxy-gkt8j                          1/1     Running    0          10m
kube-proxy-gzwtt                          1/1     Running    0          2m18s
kube-scheduler-ctrl.srv.world             1/1     Running    0          10m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS     RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     Pending    0          28s
calico-node-s6hct                         0/1     Init:0/3   0          28s
calico-node-sqgdz                         0/1     Init:2/3   0          28s
calico-node-vlrvf                         0/1     Init:0/3   0          28s
coredns-787d4945fb-bsj9h                  0/1     Pending    0          10m
coredns-787d4945fb-npktq                  0/1     Pending    0          10m
etcd-ctrl.srv.world                       1/1     Running    0          10m
kube-apiserver-ctrl.srv.world             1/1     Running    0          10m
kube-controller-manager-ctrl.srv.world    1/1     Running    0          10m
kube-proxy-6f6nm                          1/1     Running    0          4m33s
kube-proxy-gkt8j                          1/1     Running    0          10m
kube-proxy-gzwtt                          1/1     Running    0          2m20s
kube-scheduler-ctrl.srv.world             1/1     Running    0          10m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS     RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     Pending    0          30s
calico-node-s6hct                         0/1     Init:0/3   0          30s
calico-node-sqgdz                         0/1     Init:2/3   0          30s
calico-node-vlrvf                         0/1     Init:0/3   0          30s
coredns-787d4945fb-bsj9h                  0/1     Pending    0          10m
coredns-787d4945fb-npktq                  0/1     Pending    0          10m
etcd-ctrl.srv.world                       1/1     Running    0          10m
kube-apiserver-ctrl.srv.world             1/1     Running    0          10m
kube-controller-manager-ctrl.srv.world    1/1     Running    0          10m
kube-proxy-6f6nm                          1/1     Running    0          4m35s
kube-proxy-gkt8j                          1/1     Running    0          10m
kube-proxy-gzwtt                          1/1     Running    0          2m22s
kube-scheduler-ctrl.srv.world             1/1     Running    0          10m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS     RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     Pending    0          32s
calico-node-s6hct                         0/1     Init:0/3   0          32s
calico-node-sqgdz                         0/1     Init:2/3   0          32s
calico-node-vlrvf                         0/1     Init:1/3   0          32s
coredns-787d4945fb-bsj9h                  0/1     Pending    0          10m
coredns-787d4945fb-npktq                  0/1     Pending    0          10m
etcd-ctrl.srv.world                       1/1     Running    0          10m
kube-apiserver-ctrl.srv.world             1/1     Running    0          10m
kube-controller-manager-ctrl.srv.world    1/1     Running    0          10m
kube-proxy-6f6nm                          1/1     Running    0          4m37s
kube-proxy-gkt8j                          1/1     Running    0          10m
kube-proxy-gzwtt                          1/1     Running    0          2m24s
kube-scheduler-ctrl.srv.world             1/1     Running    0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS     RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     Pending    0          33s
calico-node-s6hct                         0/1     Init:0/3   0          33s
calico-node-sqgdz                         0/1     Init:2/3   0          33s
calico-node-vlrvf                         0/1     Init:1/3   0          33s
coredns-787d4945fb-bsj9h                  0/1     Pending    0          10m
coredns-787d4945fb-npktq                  0/1     Pending    0          10m
etcd-ctrl.srv.world                       1/1     Running    0          10m
kube-apiserver-ctrl.srv.world             1/1     Running    0          10m
kube-controller-manager-ctrl.srv.world    1/1     Running    0          10m
kube-proxy-6f6nm                          1/1     Running    0          4m38s
kube-proxy-gkt8j                          1/1     Running    0          10m
kube-proxy-gzwtt                          1/1     Running    0          2m25s
kube-scheduler-ctrl.srv.world             1/1     Running    0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          41s
calico-node-s6hct                         0/1     Init:1/3            0          41s
calico-node-sqgdz                         0/1     Init:2/3            0          41s
calico-node-vlrvf                         0/1     Init:2/3            0          41s
coredns-787d4945fb-bsj9h                  0/1     ContainerCreating   0          11m
coredns-787d4945fb-npktq                  0/1     ContainerCreating   0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          4m46s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m33s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          43s
calico-node-s6hct                         0/1     Init:2/3            0          43s
calico-node-sqgdz                         0/1     Init:2/3            0          43s
calico-node-vlrvf                         0/1     Init:2/3            0          43s
coredns-787d4945fb-bsj9h                  0/1     ContainerCreating   0          11m
coredns-787d4945fb-npktq                  0/1     ContainerCreating   0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          4m48s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m35s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          45s
calico-node-s6hct                         0/1     Init:2/3            0          45s
calico-node-sqgdz                         0/1     Init:2/3            0          45s
calico-node-vlrvf                         0/1     Init:2/3            0          45s
coredns-787d4945fb-bsj9h                  0/1     ContainerCreating   0          11m
coredns-787d4945fb-npktq                  0/1     ContainerCreating   0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          4m50s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m37s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          47s
calico-node-s6hct                         0/1     Init:2/3            0          47s
calico-node-sqgdz                         0/1     Running             0          47s
calico-node-vlrvf                         0/1     Init:2/3            0          47s
coredns-787d4945fb-bsj9h                  0/1     ContainerCreating   0          11m
coredns-787d4945fb-npktq                  0/1     ContainerCreating   0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          4m52s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m39s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          48s
calico-node-s6hct                         0/1     Init:2/3            0          48s
calico-node-sqgdz                         0/1     Running             0          48s
calico-node-vlrvf                         0/1     Init:2/3            0          48s
coredns-787d4945fb-bsj9h                  0/1     ContainerCreating   0          11m
coredns-787d4945fb-npktq                  0/1     ContainerCreating   0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          4m53s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m40s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          52s
calico-node-s6hct                         0/1     Init:2/3            0          52s
calico-node-sqgdz                         1/1     Running             0          52s
calico-node-vlrvf                         0/1     Init:2/3            0          52s
coredns-787d4945fb-bsj9h                  0/1     ContainerCreating   0          11m
coredns-787d4945fb-npktq                  0/1     ContainerCreating   0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          4m57s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m44s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          54s
calico-node-s6hct                         0/1     Init:2/3            0          54s
calico-node-sqgdz                         1/1     Running             0          54s
calico-node-vlrvf                         0/1     Init:2/3            0          54s
coredns-787d4945fb-bsj9h                  0/1     ContainerCreating   0          11m
coredns-787d4945fb-npktq                  0/1     ContainerCreating   0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          4m59s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m46s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS              RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   0/1     ContainerCreating   0          61s
calico-node-s6hct                         0/1     Init:2/3            0          61s
calico-node-sqgdz                         1/1     Running             0          61s
calico-node-vlrvf                         0/1     Running             0          61s
coredns-787d4945fb-bsj9h                  1/1     Running             0          11m
coredns-787d4945fb-npktq                  1/1     Running             0          11m
etcd-ctrl.srv.world                       1/1     Running             0          11m
kube-apiserver-ctrl.srv.world             1/1     Running             0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running             0          11m
kube-proxy-6f6nm                          1/1     Running             0          5m6s
kube-proxy-gkt8j                          1/1     Running             0          11m
kube-proxy-gzwtt                          1/1     Running             0          2m53s
kube-scheduler-ctrl.srv.world             1/1     Running             0          11m
mahsan@ctrl:~$ kubectl get pods -n kube-system
NAME                                      READY   STATUS    RESTARTS   AGE
calico-kube-controllers-7bdbfc669-6hc55   1/1     Running   0          63s
calico-node-s6hct                         0/1     Running   0          63s
calico-node-sqgdz                         1/1     Running   0          63s
calico-node-vlrvf                         0/1     Running   0          63s
coredns-787d4945fb-bsj9h                  1/1     Running   0          11m
coredns-787d4945fb-npktq                  1/1     Running   0          11m
etcd-ctrl.srv.world                       1/1     Running   0          11m
kube-apiserver-ctrl.srv.world             1/1     Running   0          11m
kube-controller-manager-ctrl.srv.world    1/1     Running   0          11m
kube-proxy-6f6nm                          1/1     Running   0          5m8s
kube-proxy-gkt8j                          1/1     Running   0          11m
kube-proxy-gzwtt                          1/1     Running   0          2m55s
kube-scheduler-ctrl.srv.world             1/1     Running   0          11m
mahsan@ctrl:~$ kubectl get nodes
NAME                STATUS   ROLES           AGE     VERSION
ctrl.srv.world      Ready    control-plane   11m     v1.26.0
snode01.srv.world   Ready    <none>          5m11s   v1.26.0
snode02.srv.world   Ready    <none>          2m58s   v1.26.0
mahsan@ctrl:~$  kubectl create deployment nginx-app --image=nginx --replicas=2
deployment.apps/nginx-app created
mahsan@ctrl:~$ kubectl get pods -n kube-systemkubectl get deployment nginx-app
Error from server (NotFound): namespaces "kube-systemkubectl" not found
Error from server (NotFound): namespaces "kube-systemkubectl" not found
Error from server (NotFound): namespaces "kube-systemkubectl" not found
mahsan@ctrl:~$ kubectl get deployment nginx-app
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
nginx-app   0/2     2            0           12s
mahsan@ctrl:~$ kubectl get deployment nginx-app -o wide
NAME        READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES   SELECTOR
nginx-app   0/2     2            0           17s   nginx        nginx    app=nginx-app
mahsan@ctrl:~$ kubectl get deployment nginx-app -o wide
NAME        READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES   SELECTOR
nginx-app   1/2     2            1           19s   nginx        nginx    app=nginx-app
mahsan@ctrl:~$ kubectl get deployment nginx-app -o wide
NAME        READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES   SELECTOR
nginx-app   2/2     2            2           30s   nginx        nginx    app=nginx-app
mahsan@ctrl:~$ kubectl get pods
NAME                        READY   STATUS    RESTARTS   AGE
nginx-app-5d47bf8b9-cj2tw   1/1     Running   0          40s
nginx-app-5d47bf8b9-hhsc8   1/1     Running   0          40s
mahsan@ctrl:~$ kubectl get pods -o wide
NAME                        READY   STATUS    RESTARTS   AGE   IP               NODE                NOMINATED NODE   READINESS GATES
nginx-app-5d47bf8b9-cj2tw   1/1     Running   0          43s   172.16.186.65    snode01.srv.world   <none>           <none>
nginx-app-5d47bf8b9-hhsc8   1/1     Running   0          43s   172.16.211.129   snode02.srv.world   <none>           <none>
mahsan@ctrl:~$  kubectl expose deployment nginx-app --type=NodePort --port=80
service/nginx-app exposed
mahsan@ctrl:~$ kubectl get svc
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP        13m
nginx-app    NodePort    10.104.223.245   <none>        80:30462/TCP   6s
mahsan@ctrl:~$ kubectl describe svc nginx-app
Name:                     nginx-app
Namespace:                default
Labels:                   app=nginx-app
Annotations:              <none>
Selector:                 app=nginx-app
Type:                     NodePort
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.104.223.245
IPs:                      10.104.223.245
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  30462/TCP
Endpoints:                172.16.186.65:80,172.16.211.129:80
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   <none>
mahsan@ctrl:~$
mahsan@ctrl:~$ curl http://192.168.0.71:30462
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
mahsan@ctrl:~$ curl http://192.168.0.72:30462
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
mahsan@ctrl:~$ curl http://192.168.0.70:30462

mahsan@ctrl:~$
mahsan@ctrl:~$



</pre>