~~~
yum -y install deltarpm
yum -y upgrade
yum -y install yum-utils net-util epel-release vim-enhanced man-pages.noarch man-pages-ja.noarch git sysstat psmisc iptraf-ng htop lsof iotop nkf wget aria2 tree bind-utils net-tools
~~~

~~~
yum -y install gcc make kernel-devel epel-release
yum -y groupinstall "Development tools"
~~~

~~~
sed -i "s/SELINUX=enforcing/SELINUX=permissive/" /etc/selinux/config
~~~