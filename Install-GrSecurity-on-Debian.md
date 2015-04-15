[Configure and Install GrSecurity WikiBooks](https://en.wikibooks.org/wiki/Grsecurity/Configuring_and_Installing_grsecurity)

[How to Compile GrSecurity Patched](http://ixorthings.blogspot.fi/2014/06/how-to-compile-grsecurity-patched.html)


This is just a short write up of how to do it. Use your brain and don't just copy paste instructions. Make sure you use version numbers relevant to your version of Debian and kernel version.
<pre>
# cd /usr/src

# wget https://grsecurity.net/stable/grsecurity-3.1-3.2.68-201503182213.patch

# wget https://www.kernel.org/pub/linux/kernel/v3.x/linux-3.2.68.tar.xz

# tar xpvf linux-3.2.68.tar.xz

# cd linux-3.2.68

# cd ..

# patch -p1 < grsecurity-3.1-3.2.68-201503182213.patch

# make menuconfig

# fakeroot make deb-pkg


# cd ..

# dpkg -i *.deb
</pre>