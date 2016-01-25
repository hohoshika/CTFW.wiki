# CTFW環境をclone
git clone https://github.com/yamaguchi05/CTFW.git
cd CTFW/

# centos7のboxを追加（atlas.hashicorp.comから）
vagrant init grtjn/centos-7.0
vi Vagrantfile
-------------------
config.vm.box = "grtjn/centos-7.0"
-------------------

vagrant up


# chefのバージョンが古いため最新の設定にあわせる
knife solo init .
mv solo.rb solo.rb.bak


# sshの設定をし、vagrant環境へアクセスできることを確認
# vagrant環境にログインできたら、何もしないでexitでOK
vagrant ssh-config >> ~/.ssh/config
vagrant ssh



# Vagrantfileにネットワーク関連の設定を追加
# 「vagrant up」後、Mac側で「less /etc/hosts」で確認できる
vagrant plugin install vagrant-hostsupdater

vi Vagrantfile
-------------------
config.vm.network "forwarded_port", guest: 80, host: 8080

config.vm.network "private_network", ip: "192.168.33.10"
config.vm.hostname = "aoshika"
config.hostsupdater.aliases = ["aoshika.com", "aoshika.dev"]
-------------------


# knife-soloを実行し、vagrantで作った環境を整える
# chefをvagrant環境へインストール
knife solo prepare ctfw
# vagrant環境へapache, phpなどをインストール
knife solo cook ctfw


# CTFW環境をclone
git clone https://github.com/yamaguchi05/CTFW.git
cd CTFW/

# centos7のboxを追加（atlas.hashicorp.comから）
vagrant init grtjn/centos-7.0
vi Vagrantfile
-------------------
config.vm.box = "grtjn/centos-7.0"
-------------------

vagrant up


# chefのバージョンが古いため最新の設定にあわせる
knife solo init .
mv solo.rb solo.rb.bak


# sshの設定をし、vagrant環境へアクセスできることを確認
# vagrant環境にログインできたら、何もしないでexitでOK
vagrant ssh-config >> ~/.ssh/config
vagrant ssh



# Vagrantfileにネットワーク関連の設定を追加
# 「vagrant up」後、Mac側で「less /etc/hosts」で確認できる
vagrant plugin install vagrant-hostsupdater

vi Vagrantfile
-------------------
config.vm.network "forwarded_port", guest: 80, host: 8080

config.vm.network "private_network", ip: "192.168.33.10"
config.vm.hostname = "aoshika"
config.hostsupdater.aliases = ["aoshika.com", "aoshika.dev"]
-------------------


# knife-soloを実行し、vagrantで作った環境を整える
# chefをvagrant環境へインストール
knife solo prepare ctfw
# vagrant環境へapache, phpなどをインストール
knife solo cook ctfw
