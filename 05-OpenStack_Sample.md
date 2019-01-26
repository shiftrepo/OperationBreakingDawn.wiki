とりあえず貼っつけ
~~~
. keystonerc_admin 
openstack project cereate -- descriription "Project for Sample" Sample
openstack project list
openstack user create --project Sample --password ctcalice --email alice@domain.com alice
openstack user list
openstack role add --user alice --project Sample _member_
openstack role list
cp keystonerc_admin keystonerc_admin alice
[root@control000 ~(keystone_admin)]# vi alickeystonerc_alice 
"keystonerc_alice" [noeol] 11L, 325Cunset OS_SERVICE_TOKEN
    export OS_USERNAME=admin
    export OS_PASSWORD='openstack'
    export OS_AUTH_URL=http://10.0.2.6:5000/v3
    export PS1='[\u@\h \W(keystone_admin)]\$ '

export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_IDENTITY_API_VERSION=3

. keystonerc_alice 
glance image-create --name Cirros --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare --file /media/sf_git/cirros-0.4.0-x86_64-disk.img
glance image-create --name Ubuntu --property desctiption="ubuntu imagge" --disk-format qcow2 --container-format baare --file /media/sf_git/cirros-0.4.0-x86_64-disk.img  --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bar --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare  --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare - --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare -- --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare --fU --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare --fb --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare --u --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare -n --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bare t --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bareu --property desctiption="cirros 0.4.0 imagge" --disk-format qcow2 --container-format bar imagge" --disk-format qcow2 --container-format bar imagge" --disk-format qcow2 --container-format bare imagge" --disk-format qcow2 --container-format bare  imagge" --disk-format qcow2 --container-format bare - imagge" --disk-format qcow2 --container-format bare --imagge" --disk-format qcow2 --container-format bare --f imagge" --disk-format qcow2 --container-format bare --fi imagge" --disk-format qcow2 --container-format bare --fil imagge" --disk-format qcow2 --container-format bare --file imagge" --disk-format qcow2 --container-format bare --file  imagge" --disk-format qcow2 --container-format bare --file / imagge" --disk-format qcow2 --container-format bare --file /mU imagge" --disk-format qcow2 --container-format bare --file /mb imagge" --disk-format qcow2 --container-format bare --file /u imagge" --disk-format qcow2 --container-format bare --file n imagge" --disk-format qcow2 --container-format bare --filet imagge" --disk-format qcow2 --container-format bare --filu imagge" --disk-format qcow2 --container-format bare --fi imagge" --disk-format qcow2 --container-format bare --f
trusty-server-cloudimg-arm64-disk1.img 
glance image-list
. keystonerc_admin 
openstack netwokrk create --share --external Public
openstack network list
openstack subnet create --network Public --no-dhcp --ip-version 4 --gateway 10.0.2.2 --allocation-pool start=10.0.2.100 ,end=10.0.2.150 --subnet-range 10.0.2.0/24 Public-Subnet
. keystonerc_alice
openstack network create Sample-Private
openstack subnet create --network Sample-Private --dhcp --ip-version 4 --gateway 10.2.2.254 --allocation-pool start=10.2.2.101,end=10.2.2.150 --subnet-range 10.2.2.0/24 SamplePrivate-Subnet
openstack router create Sample-Router
neutron net-external-list
neutron router-gateway-set Sample-Router Public
neutron router-interface-add Finace-Router SamplePrivate-Subnet

openstack security group create --description "Security Group for Sample" Sample-SecGrp
openstack security group rule create --proto icmp Sample-SecGrp
openstack security group rule create --proto tcp --dst-port 80 Sample-SecGrp
openstack security group rule create --proto tcp --dst-port 443 Sample-SecGrp
openstack security group rule create --proto tcp --dst-port 22 Sample-SecGrp
openstack security group ruerule list
openstack keypair create Sample-KeyPair > finance-keypair.pem
chmod 400 finance-keypair.pem 
. keystonerc_alice 
chmod 4000 finance-keypair.pem
nova boot --flavor m1.tiny --image Cirros --security-groups Sample-SecGrp --key-name Sample-KeyPair --nic net-name=Sample-Private Sample-Web1
openstack floating ip create Public
openstack floating ip create Public
openstack floating ip list
nova list
openstack port list
~~~