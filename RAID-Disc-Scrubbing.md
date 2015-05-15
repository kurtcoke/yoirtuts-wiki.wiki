Linux RAID with MDAM:


*[http://www.tldp.org/HOWTO/Software-RAID-HOWTO-6.html Software RAID Howto]
*[http://www.tjansson.dk/2011/02/building-a-powerful-cheap-and-silent-linux-nas-server/ Data Scrubbing of RAID Array]
*[http://serverfault.com/questions/369132/maintain-raid-to-keep-it-healthy-data-scrub Keep RAID Array Healthy]
*[http://blog.ringerc.id.au/2010/04/use-linux-software-raid-cron-raid.html Why You Should Your RAID Arrays Regularly]
*[https://wiki.archlinux.org/index.php/RAID#RAID_Maintenance Arch Wiki RAID Maintenence]
*[http://serverfault.com/questions/588217/how-often-should-i-scrub-my-raid How Often to Do Data Scrubbing]


View status of RAID arrays:
<pre>
# cat /proc/mdstat 
Personalities : [linear] [multipath] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10] 
md11 : active raid1 sda2[2] sdb2[3]
      488058688 blocks super 1.2 [2/2] [UU]
      
md10 : active raid1 sda1[2] sdb1[3]
      194368 blocks super 1.2 [2/2] [UU]
      
unused devices: <none>
</pre>

==Check Hardrives:==

1. RAID Scrubbing

2. Use S.M.A.R.T



RAID Scrubbing: (Very Simple Method)

*[http://www.gentoo-wiki.info/HOWTO_Gentoo_Install_on_Software_RAID#Data_Scrubbing Data Scrubbing Gentoo Wiki]


"With a modern kernel, >=2.6.16, this command will initiate a data consistency check and a unreadable block check: reading all blocks, checking them for consistency, and attempting to rewrite unreadable blocks:"
<pre>
echo check >> /sys/block/mdX/md/sync_action

</pre>

* [https://web.archive.org/web/20130419074430/http://en.gentoo-wiki.com/wiki/RAID/Software RAID Gentoo Wiki]

"In short: Especially if you run a RAID5 array, trigger an active bad block check on a regular basis, or there is a high chance of hidden bad blocks making your RAID unusable during reconstruction."



Notice this version is different to the method in the blog. This one works.
<pre>
#!/bin/bash
for f in /sys/block/md* ; do 
    echo check > $f/md/sync_action
done
</pre>


<pre>
# echo check >> /sys/block/md10/md/sync_action

# echo check >> /sys/block/md11/md/sync_action

</pre>

View process:


</pre>
 cat /proc/mdstat
</pre>


One Liner to see RAID Arrays:
<pre>
# for f in /sys/block/md*;do echo $f;done;

/sys/block/md10
/sys/block/md11

</pre>

Configure MDADM to notify server admin when there is something wrong with one of the hardrives:

<pre>
sudo vim /etc/mdadm/mdadm.conf
</pre>
The sysadmin's email should be in this config file:
<pre>
# This is /etc/mdadm/mdadm.conf
MAILADDR admin@example.com
ARRAY /dev/md/10 metadata=1.2 UUID=04040873:f375aaea:8dbdb090:cf7c93fa name=ubuntu:10
ARRAY /dev/md/11 metadata=1.2 UUID=51a93042:65a1dafe:20a0a873:a94a518e name=ubuntu:11
</pre>

MDADM also has its own built in checking but only happens one Sunday of each month:

<pre>
# /etc/cron.d/mdadm
57 0 * * 0 root if [ -x /usr/share/mdadm/checkarray ] && [ $(date +\%d) -le 7 ]; then /usr/share/mdadm/checkarray --cron --all --idle --quiet;fi

</pre>

I think that the script /usr/share/mdadm/checkarray does several checks on hardrives including data scrubbing.
