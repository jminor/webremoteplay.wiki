# Setting up your own PeerJS server

If you use PeerJS without configuring a server, it will default to a server run by the folks who make PeerJS. You might want to run your own though, in case theirs is down, or you want more control or customization. I have had good success running a PeerJS server on an "always free" Oracle Cloud VM.

Here is more information about the PeerJS server: https://github.com/peers/peerjs-server

Here is an example of how to set this up yourself on Oracle Cloud:

**Step 1.** Sign up for a a "free tier" account here: https://www.oracle.com/cloud/ You'll likely get some credits for trying more expensive features, but for this tutorial you'll only use the free tier compute virtual machine (VM) instances, which are always free even after your trial period ends. These free compute instances (aka Linux servers) are not very powerful, but they are fine for small stuff.

**Step 2.** During the signup, you will pick a default physical location for your VM. Options usually include US West, US East, Europe, Asia, etc. The physical location of your cloud stuff can affect the turn-around time for network traffic to/from anyone contacting it. If you have a hunch about where this traffic will be, then choose something close by. Later you *can* make cloud servers elsewhere, but the free tier is limited to just the default one you pick during sign up. If you're unsure about this, just pick the one closest to where you live.

**Step 3.** Navigate to the "Compute Instances" area via the menu in the top left. Press the "Create Instance" button. This is where you will create a new Linux server virtual machine. Give it a name, like "My PeerJS Server" or something.

**Step 4.** You will create this inside a "compartment" which is just an organizational group for people/companies making hundreds of cloud instances. You only have 1 compartment, so pick that.

**Step 5.** Next, you will pick an "availability domain" which also only matters if you have lots of instances. Just accept the default.

**Step 6.** Now choose an "image". The image is the specific operating system and pre-installed software that you want. The free tier has only a couple of choices. I recommend either "Canonical Ubuntu 20" or the default "Oracle Linux 7.9". You can find loads of tutorials about Ubuntu on the web, and Oracle Linux seems to have some stuff pre-configured to work well on this Oracle Cloud system. The rest of this tutorial assumes you picked "Oracle Linux 7.9".

**Step 7.** Now choose a "shape". This is what kind of (virtual) hardware you want, like memory (RAM) CPU speed, etc. Again the free tier only gives you one choice: VM.Standard.E2.1.Micro which has 1 CPU, 1 GM of RAM, and 0.48 Gbps bandwidth. If you want/need more than that, you can use your free credits to try something else. Let's pick the free one.

**Step 8.** For networking, ... not sure what this looks like when you first set it up... You want to use your only default virtual cloud network, using a "Public Subnet" and **assign a public IP address**.

**Step 9.** SSH keys: If you haven't used SSH keys before, use the "Generate SSH key pair" option and save **both** the private and public key. If you are already familiar with SSH keys, and you have one already, then you can upload your *public* key (e.g. `~/.ssh/id_rsa.pub`).

Note: this SSH key will be the only way to connect to your new compute VM instance. There is no password, only a key. If you lose the keys, then you'll have to delete the instance and make a fresh one.

**Step 10.**  Boot volume. Accept the default (no encryption).

**Step 11.** Push the "Create" button. Then you will see a status page where the VM is in an orange "provisioning" state while it gets set up. The status page will auto-update so you can watch the public IP address appear, and eventually it will switch to a green "running" state. From here you can always Stop, Start, or Reboot it. If you want to delete it permanently, use the More Actions... menu and choose Terminate.

**Step 12.** Now we're going to connect to it using your normal commandline terminal. Find and copy the public IP address of your server from the status page in Step 11. Let's say it was `1.2.3.4`. Then in your terminal use `ssh opc@1.2.3.4` The `opc` username is the default for Oracle Linux. If you chose an Ubuntu image, then the username will be `ubuntu`. Either way the username is listed under the IP address in the status page. If you are unable to log in, refer to Step 9 where you set up your SSH keys.

**Step 13.** Installing peerjs:

```
% ssh your-cloud-host
% mkdir peerjs
% cd peerjs
% sudo yum install -y oracle-nodejs-release-el7 oracle-release-el7
% sudo yum install -y npm
% sudo npm install -g n
% sudo n stable
% sudo npm install peer -g
% sudo iptables -I INPUT 5 -i ens3 -p tcp --dport 9001 -m state --state NEW,ESTABLISHED -j ACCEPT
% peerjs --port 9001 --key remoteplay --path /remoteplay
```

**Step 14.** Firewalls.

In the previous step, you ran `iptables` to open a port in the firewall running on your VM, but there's also a firewall/routing system in the Oracle Cloud setup that you need to open as well. From your Oracle Cloud instance status page, locate the link called "Virtual Cloud Network" under Instance Details. That will send you to the Networking / Virtual Cloud Network configuration page. You can think of this like the network router hardware between your VM and the public Internet. If you had a bunch of VMs they could all live behind this one router. Click on "Public Subnet" and then "Default Security List" to find the configuration for the firewall.

Press the "Add Ingress Rule" button. Ingress means incoming network traffic. Fill in these details:
- Stateless: NO
- Source Type: CIDR
- Source CIDR: 0.0.0.0/0
- IP Protocol: TCP
- Source Port Range: (blank)
- Destination Port Range: 9001
- Description: PeerJS

**Step 15.** Test it out. You should now be able to use these settings in your PeerJS connection (replacing `1.2.3.4` with your VM's IP address:

```
var peer = new Peer({
	host: '1.2.3.4',
    port: 9001,
    path: '/remoteplay',
    key: 'remoteplay'
});
```

**Step 16.** So far you're only running the PeerJS server from your SSH connection. That means if you disconnect, your PeerJS server will stop. Instead, you want to make sure it stays running, and that it starts up any time the VM reboots.

If you want it to stay running, even after a reboot, paste this into a `peerjs.service` file:
```
[Unit]
Description=PeerJS Server
After=local-fs.target network-online.target

[Service]
User=opc
NoNewPrivileges=true
WorkingDirectory=/home/opc/peerjs
ExecStart=/usr/local/bin/peerjs --port 9001 --key remoteplay --path /remoteplay
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then copy it into `/etc/systemd/system/` and run `sudo systemctl start peerjs` and then `sudo systemctl enable peerjs`. You can watch the log from it via `journalctl`

