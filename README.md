# Setting up a kubernetes cluster in a homelab environment

Goal: Learn about kubernetes in AI research environments. Setup a cluster
involving one virtual machine acting as a control plane and two computers with
real GPU hardware as worker nodes. One has an AMD GPU, the other an nvidia
hardware.

## Daily Log

24 Nov 2026
I researched some methods of doing this. I learned that Ubuntu has become a
popular OS for AI research. I looked into modern ways of managing Ubuntu
installations. I read about Metal as a Service (MAAS) and decided it would be
worth using it to manage the installs as a learning exercise.

25 Nov 2026
I setup a VLAN called k8s_lab on my network. My network consists of a router,
managed switch, and a couple of access points all running openWRT. Adding the
VLAN and ensuring my desktop computer could access it was fairly trivial. I
have a NAS that already is powered on 24 hours/day, so I used libvirt to setup
a new VM and installed Ubuntu Server 26.04 LTS. I installed the MAAS snap.

30 Nov 2026
I set the ports that the workers plugged into to be access ports on the
switch, and the machines were set to PXE boot. I commissioned the two
worker computers, and then provisioned them after picking the storage layout.

3 Dec 2026
I began creating ansible playbooks to set the servers up the way that I wanted
them. Just some hardening measures and firewall settings.

4 Dec 2026
Researching k8s and the different methods of setup. There are learning
environments, but they seem to be ideal for setting up clusters on single
physical nodes. I'm looking up setting production grade clusters.

10 Dec 2026
I added ansible playbooks for setting up containerd, CNI, and installing
kubernetes binaries. This includes allowing ports through the firewall turning
on IP forwarding, and disabling swap.

11 Dec 2026
I'm learning about ansible roles and am going to convert my ansible stuff so
far to use roles. I'm going to take the opportunity to start a git repo, and
push everything to github as well.
