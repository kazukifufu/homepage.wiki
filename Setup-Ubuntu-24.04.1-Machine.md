- リブート後に実施した作業
  - Software Updateの適用
     ```
     sudo apt update
     sudo apt upgrade
     ```
  - sshサーバーの導入
    - Reference: [OpenSSH Server](https://ubuntu.com/server/docs/openssh-server)
    - openssh-serverの導入
      - パッケージの導入
      ```
      sudo apt update
      sudo apt install openssh-server
      ```
      - openssh-server実行状況の確認
      ```
      sudo systemctl status ssh
      ```
      - 実行されていない場合は、自動実行の設定と手動起動を実施
      ```
      sudo systemctl enable ssh
      sudo systemctl start ssh
      ```
      - パスワードによる認証を可能にする場合は、#PasswordAuthentication yes の行頭の#を削除し保存し、openssh-serverを再起動する
      ```
      sudo vi /etc/ssh/sshd_config
      sudo systemctl restart ssh
      ```
      - パスワードによる認証を可能にせず、公開鍵を使う場合は、下記コマンドで公開鍵・秘密鍵を作成し、公開鍵をログイン先のサーバーに登録する
      ```
      ssh-keygen -t rsa -b 4096
      cat ~/.ssh/id_rsa.pub
        * copy texts of above file and paste texts to the following file of the target server
      ~/.ssh/authorized_keys 
      ```
      - Firewallの設定変更
      ```
      sudo ufw enable
      sudo ufw allow ssh
      sudo ufw status
      ```
  - XRDPのセットアップ <br>
    _これまでは、オープンソースで開発されているxRDPを導入(24.04からの標準機能ではログインできなかった、深掘りはできていない)_
    - パッケージの導入
    ```
    sudo apt update
    sudo apt install xrdp
    ```
    - 実行状況の確認
    ```
    sudo systemctl status xrdp
    ```
    - SSLキーの確認
    ```
    ls -l /etc/ssl/private/ssl-cert-snakeoil.key
    ```
    - xrdpユーザーをssl-certグループに追加
    ```
    sudo adduser xrdp ssl-cert
    ```
    - UFWの設定追加のために、どのポートの変更が必要かログから確認する(ポート3389のオープンが必要)
    ```
    tail -f /var/log/ufw.log <br>
    sudo ufw allow from 10.0.0.0/8 to any port 3389 proto tcp
    sudo ufw allow xxxx
    ```
    - Microsoft Remote Desktopから接続した時に、ユーザーID・パスワード入力後 画面がブラックアウトするため、Ubuntuを再起動(再起動によりなぜ状況が改善するか未確認)
    ```
    sudo shutdown -r now
    ```
  <br>
    - 残課題
      - 使用するキーボードとキーマッピング問題

  - Docker Engineの導入
    - Reference: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
    ```
    for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
    ```
    - "Docker Engine comes bundled with [Docker Desktop for Linux](https://docs.docker.com/desktop/install/linux/). This is the easiest and quickest way to get started."という記載があったため、Docker Desktop for Linuxを導入することを決定
    - Validate KVM environment
    ```
    modprobe kvm
    modprobe kvm_intel
    lsmod | grep kvm
    ls -al /dev/kvm
    sudo usermod -aG kvm $USER
    ````
    - [Install Docker Desktop on Ubuntu](https://docs.docker.com/desktop/install/linux/ubuntu/)
    - kubernetesも導入されることがわかったため、現時点で使う予定のない機能は導入しないことに変更
    - [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)の手順に従い導入
      - Uninstall old versions
      ```
      for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
      ```
      - Install using the apt repository
      ```
      # Add Docker's official GPG key:
      sudo apt-get update
      sudo apt-get install ca-certificates curl
      sudo install -m 0755 -d /etc/apt/keyrings
      sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
      sudo chmod a+r /etc/apt/keyrings/docker.asc
      
      # Add the repository to Apt sources:
      echo \
        "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
      sudo apt-get update
      ```
      - Install the docker packages
      ```
      sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
      ```
      - Verify that the Docker Engine installation is successful by running the hello-world image
      ```
      sudo docker run hello-world
      ```
      - ユーザーxxxをdockerグループに追加 (sudo docker ... の様にsudoなしで実行出来る様に)
      ```
      sudo usermod -aG docker $USER
      ```


