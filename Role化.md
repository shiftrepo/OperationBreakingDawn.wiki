# OpenStack Ansible版

　全面的に手動コマンドと自動化した内容についての説明方法を検討する。わかりずらい。今はメモ書き程度とする。

## 前提
1. 2ノード構成＋NTP
1. ベアメタルでも仮想でも良い　説明はOracleVM
1. 内部ネットワークと外部ネットワークの2NIC  
  a)172.16.107.0/24 内部  
  b)10.0.2.0/24 外部
1. NTPはローカルHWクロックを参照  
  a)install中にntpdateコマンドを発行するが、ntpdを立ち上げているとソケットエラーとなる。  
  b)ntp.nict.jpなど外側のネットワークには繋げられない前提とするので、ローカルHWクロック参照のサーバとする。  
  c)割とまともなネットスピードが必要と考える。自宅からではnfpサーバにはなり得なかった。ntp.nict.jpと参照同期が成功していても、ntpdateが有効なntpとして認めてくれない。
1. OSはもちminimalからスタートする。それでも無駄そうなものは多いので、別途調査。
1. Docker or Ansible利用のため対話コマンドは基本的に利用しない。FIXME扱いとする。

## 初期環境
　まずはAnsibleを入れる。  
Ansibleまでの作業を、Dockerにするかどうか別途もしくは検討

### deltaアップデートと初期update
~~~
yum -y install deltarpm
yum -y update
yum -y update kernel
~~~

### ホストPCのフォルダをマウント
　Guest Additionsイメージのインストールが必要なので、必要なソフトのインストールとマウントする。  
ベアメタルならいらない。適度に外部からリソースを投入できるデバイスをマウントする。
~~~
yum -y install gcc make kernel-devel
yum -y groupinstall "Development tools"
reboot
mkdir /mnt/cdrom
mount /dev/cdrom /mnt/cdrom/
cd /mnt/cdrom
./VBoxLinuxAdditions.run
~~~
> SSHが必須だが、minimalでも設定済みであった。ので略。

### Ansibleのインストール
Pythonなんでpipでインストールしたほうがいいかもしれない。プラグイン的なものも必要かもしれない。
~~~
yum -y install epel-release
yum -y install ansible
ansible --version
~~~

### コンフィグ設定をユーザ優先設定場所にコピーし、値を設定
　etcはデフォ扱いとする。Ansibleのパス確認を無効化するなど設定する。パラメータの説明は略。あまり読み込んでいない。
~~~
cp -p /etc/ansible/ansible.cfg ${HOME}/.ansible.cfg
sed -i -e 's/#host_key_checking = False/host_key_checking = False/g' ${ANSI_LOCAL_HOME}/OracleVM_edi/ansible.cfg
sed -i -e 's/#become=True/become=True/g' ${HOME}/.ansible.cfg
sed -i -e 's/#become_method=sudo/become_method=sudo/g' ${HOME}/.ansible.cfg
sed -i -e 's/#ask_pass      = True/ask_pass = False/g' ${HOME}/.ansible.cfg
sed -i -e 's/#gathering = implicit/gathering = smart/g' ${HOME}/.ansible.cfg
sed -i -e 's/#log_path = \/var\/log\/ansible.log/log_path = \~\/.ansible\/ansible.log/g' ${HOME}/.ansible.cfg
sed -i -e 's/#forks          = 5/forks = 15/g' ${HOME}/.ansible.cfg
sed -i -e 's/#inventory      = \/etc\/ansible\/hosts/inventory = \${ANSI_LOCAL_HOME}\/inventory\/hosts.ini/g' ${HOME}/.ansible.cfg
~~~

> 「[DEPRECATION WARNING]: DEFAULT_ASK_SUDO_PASS」なのでASK_SUDO_PASSオプションは使わない
`sed -i -e 's/#ask_sudo_pass = True/ask_sudo_pass = False/g' ${HOME}/.ansible.cfg`

> ここら辺りでVMノードをクローンして増やす
> 1. ホストオンリーはマスターのみでいい
> 1. externalからinternalを設定する

### SSHのキーを生成　FIXME:対話式をやめる。要Ansible化
　バリバリの固定値。。。
~~~
ssh-keygen -t rsa
ssh-copy-id -o StrictHostKeyChecking=no -i ~/.ssh/id_rsa.pub localhost
ssh-copy-id -o StrictHostKeyChecking=no -i ~/.ssh/id_rsa.pub 10.0.2.8
~~~

ワークディレクトリの作成は適当に
`mkdir -vp /media/sf_git/shift/Ansible`

### 環境変数に設定　FIXME:要Ansible化
　色々増えると思うが。。。一旦
~~~
cat <<EOF >> ${HOME}/.bash_profile
ANSI_LOCAL_HOME=/media/sf_git/shift/Ansible
export ANSI_LOCAL_HOME
EOF
source .bash_profile
~~~

### ディレクトリ作成　FIXME:要Ansible化
　まぁこの辺はインフラ経験者に任せたい。  
ちなみに、ステージで設定値を本番と試験で分けることができる。  
OpenStackeを本番に適用できなくても、便利すぎて泣けてくる。  
OpenStackでなくても利用すべき。もちろん別途公式に従う。
https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html#directory-layout
~~~
mkdir -vp ${ANSI_LOCAL_HOME}/inventory/
mkdir -vp ${ANSI_LOCAL_HOME}/group_vars/
mkdir -vp ${ANSI_LOCAL_HOME}/ansible_templates
mkdir -vp ${ANSI_LOCAL_HOME}/ansible_dest
touch ${ANSI_LOCAL_HOME}/group_vars/all.yml
touch ${ANSI_LOCAL_HOME}/group_vars/internal.yml
touch ${ANSI_LOCAL_HOME}/group_vars/external.yml
mkdir -vp ${ANSI_LOCAL_HOME}/host_vars/
cat <<EOF >> ${ANSI_LOCAL_HOME}/inventory/hosts.ini
[external]
10.0.2.6
10.0.2.8

[internal]
172.16.107.10
172.16.107.20
EOF

cat <<EOF >> ${ANSI_LOCAL_HOME}/host_vars/10.0.2.6.yml
---
host_name: node000.cnt.shift
internal_ip: 172.16.107.10
EOF
cat <<EOF >> ${ANSI_LOCAL_HOME}/host_vars/10.0.2.8.yml
---
host_name: node001.cnt.shift
internal_ip: 172.16.107.20
EOF
~~~

### Hosts設定　FIXME:要Ansible化
　Ansible勉強のためHostファイルを書き換える。
なお、ドメイン名は、ノードのグルーピングだけでなくAnsibleのInventoryとして利用することを考慮する。  
ホスト名は、HWのスペックに応じたIDと連番かな？  
ドメインは役割ベースだろう。
~~~
cat <<EOF >> /etc/hosts
10.0.2.6 node000.cnt.shift
10.0.2.8 node001.cnt.shift
EOF
~~~

***
以降は自動化中途

一旦下記の単位にplaybookを分割している。インベントリ周りの説明は別途。  
手動と自動が混ざるのでわかりズラい。。。boldでコマンドを混ぜておく。
~~~
ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/hosts_deploy.yml
ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/change_internal_ifcfg.yml
ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/install_packstack_required.yml
ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/create_answercfg.yml
~~~

### ネットワーク設定
Ansibleでextarnalからhostsの配布とinternalネットワークの指定をする。  
nmcliで作成していますが、コマンドは略。playbook参照  
**ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/hosts_deploy.yml**  
**ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/change_internal_ifcfg.yml**

### 疎通とホスト登録　FIXME:要Ansible化
~~~
ssh root@10.0.2.6
ssh root@10.0.2.8
ssh root@172.16.107.10
ssh root@172.16.107.20
~~~

### packstackインストール開始
公式  
https://access.redhat.com/documentation/ja-JP/Red_Hat_Enterprise_Linux_OpenStack_Platform/4/html/Getting_Started_Guide/ch04.html  
heat系はなぜか明示的に入れないとオプションを有効にしていても利用できない。  
Heatを使うか、Ansibleを使うか、色々検証したい。体系の異なるスクリプトを増やすのは良くないので、Ansibleかな。
**ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/install_packstack_required.yml**

NetworkManagerの無効化がよくネット内で叫ばれているが、公式は下記の模様。なので、無効にしない。
> —-NetworkManager公式判断—-  
> 手順2.1 NetworkManager の無効化  
> NetworkManager を無効にする必要があるかを確認するには、以下のコマンドを実行します。  
> chkconfig --list NetworkManager  
> 結果が以下の場合、操作の必要はありません。  
> error reading information on service NetworkManager: No such file or directory  
> 結果が以下の場合、NetworkManager を無効にする必要があります。  
> NetworkManager 	0:off	1:off	2:on	3:on	4:on	5:on	6:off  

### ntp周りの確認　FIXME:要Ansible化
10.0.2.10は自前のntpサーバもどき。ntpはよくトラブルので要注意。
~~~
firewall-cmd --zone=public --add-port=123/udp --permanent
firewall-cmd --reload
nmap -sU -p 123 --script ntp-info 10.0.2.10
~~~

### ノードへのinstallと設定　FIXME:Ansible化しない？
もともとAnsibleなのでどう扱うか検討する。Role扱いで、取り込んでしまう。

`packstack --install-host=172.16.107.10,172.16.107.20`  
**ansible-playbook -v ${ANSI_LOCAL_HOME}/plays/create_answercfg.yml**  
`packstack --answer-file=/media/sf_git/shift/Ansible/ansible_dest/answer.cfg`  

しかし、なぜかbrideインタフェースがDNSを引き継いでくれない。よって一回落ちる。bridgeにDNSを設定して再実行すると成功する。