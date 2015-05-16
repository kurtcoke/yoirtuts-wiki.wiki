Here is a iptables rule template. I don't take responsibility for your security breaches. Modify it
to suit your needs. This is not the most secure template, just something to get your started with Iptables.


<pre>
*filter
#:INPUT ACCEPT []
:FORWARD ACCEPT []
:OUTPUT ACCEPT []

# loopback allowed
-A INPUT -i lo -j ACCEPT

# Accept ping and traceroute (needs icmp)
# From wiki.centos.org/HowTos/OS_Protection
# tinyurl.com/l32mxy
-A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Log anything on eth0 claiming it's from a local or non-routable network
# If you're using one of these local networks, remove it from the list below
-A INPUT -i eth0 -s 10.0.0.0/8 -j LOG --log-prefix "IP DROP SPOOF A: "
-A INPUT -i eth0 -s 172.16.0.0/12 -j LOG --log-prefix "IP DROP SPOOF B: "
-A INPUT -i eth0 -s 192.168.0.0/16 -j LOG --log-prefix "IP DROP SPOOF C: "
-A INPUT -i eth0 -s 224.0.0.0/4 -j LOG --log-prefix "IP DROP MULTICAST D: "
-A INPUT -i eth0 -s 240.0.0.0/5 -j LOG --log-prefix "IP DROP SPOOF E: "
-A INPUT -i eth0 -d 127.0.0.0/8 -j LOG --log-prefix "IP DROP LOOPBACK: "





# Established connections allowed
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT

# SSH 
# Same port as specified in sshd_config
-A INPUT -p tcp -m tcp  --dport 22 -j ACCEPT 

# SNMP allows from oit monitoring systems
#-A INPUT -p udp -m udp -s ips-allowed-here --dport 161 -j ACCEPT
# NTP servers (if any)
#-A INPUT -p udp -m udp -s ips-allowed-here --dport 123 -j ACCEPT

# allow services here. Common ones:

# Allow Apache input and output accept checks for established connections
# From http://articles.slicehost.com/2010/12/2/installing-apache-on-gentoo
-I INPUT -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT
-I OUTPUT -p tcp --sport 80 -m state --state ESTABLISHED -j ACCEPT
-I INPUT -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT
-I OUTPUT -p tcp --sport 443 -m state --state ESTABLISHED -j ACCEPT


# more services we use - ports for random services and TG listeners.


# If nothing else matches, let's pretend we aren't here
-A INPUT -p tcp -m tcp -j DROP --syn
-A INPUT -p udp -m udp -j DROP

COMMIT

</pre>


Here is how to check what rules you are currently using:
<pre>
$ sudo iptables -L
</pre>

To use the ruleset above, open up nano
editor and paste the rule set.
<pre>
$ sudo nano /etc/iptables.firewall.rules
</pre>

Then run the following commands to activate the rule set
<pre>

$ sudo iptables-restore < /etc/iptables.firewall.rules

</pre>

Check if the rules are being used or not.

<pre>
$ sudo iptables -L
</pre>
