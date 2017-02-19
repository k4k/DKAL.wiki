# Optioanl Niceness Stuff

The following steps are completely optional. They're a collection of extra setup
steps I've made on my own environment that just make working on the cluster
more enjoyable.

## Kill ssh sessions on shutdown

There's an annoying ["bug"](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=751636)
in systemd which results in a hung ssh session when shutting down a system remotely.
Since I like to cleanly shutdown each node before disconnecting it's power as
part of my cluster shutdown routine, I wanted it to terminate the ssh session
for me (as it should). The following systemd unit file fixes the problem. I've
included steps to install it and enable it below:

Put the following in /etc/systemd/system/ssh-user-session.service

~~~~
[Unit]
Description=Shutdown all ssh sessions before network
After=network.target

[Service]
TimeoutStartSec=0
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/true
ExecStop=/usr/bin/killall sshd

[Install]
WantedBy=multi-user.target
~~~~

Enable and start it:

`# systemctl enable ssh-user-sessions.service`
`# systemctl start ssh-user-sessions.service`


## Cleanly shutdown the cluster

You'll want to cleanly shutdown each node in the cluster before pulling the
usb power cable out of the controller node. Pretty easy to do in a script. I've
included mine below. Save it somewhere convenient on the controller node:

~~~~
#!/bin/bash

echo "Shutting down cluster nodes..."
for i in 1 2 3 4; do #Set number of nodes here
  ssh -i /home/pi/.ssh/id_rsa -o ConnectTimeout=10 pi@node${i} "sudo /sbin/shutdown -hP now"
  echo "node${i} shutdown."
done
sleep 10
echo "All nodes shutdown. Proceeding to shutdown controller."
/sbin/shutdown -hP now
~~~~

You can also make a cluster reboot script in the same way, just change the final
command from:

`/sbin/shutdown -hP now`

to:

`reboot`
