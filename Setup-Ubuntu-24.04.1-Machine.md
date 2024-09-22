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
    - 残課題
      - 使用するキーボードとキーマッピング問題 <br>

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
        "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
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
  - Ubuntu 24.04に導入したDockerからGPUを使用するための設定
    - Ref: [Installing the NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
    - Ubuntu 24.04導入時に関連ドライバーの導入するにチェックをつけている
    - NVIDIAのドライバがインストールされていることを確認
    ```
    nvidia-smi
    ```
    - NVIDIA Container Toolkitのインストール
    ```
    curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
    sudo apt-get update
    sudo apt-get install -y nvidia-container-toolkit
    ```
    - GPUを使用するDockerコンテナを実行
    ```
    docker run --gpus all nvidia/cuda:12.3.1-base-ubuntu22.04 nvidia-smi
    ```



  - 追加ディスクのマウント
    - OSから認識しているデバイスの確認
    ```
    sudo frisk -l
    ```
    ```
    ディスク /dev/nvme1n1: 476.94 GiB, 512110190592 バイト, 1000215216 セクタ
    Disk model: SAMSUNG MZVLQ512HBLU-00B00              
    単位: セクタ (1 * 512 = 512 バイト)
    セクタサイズ (論理 / 物理): 512 バイト / 512 バイト
    I/O サイズ (最小 / 推奨): 16384 バイト / 131072 バイト
    ディスクラベルのタイプ: gpt
    ディスク識別子: 373085B8-7313-4042-9B2E-791954C5B4F8

    デバイス        開始位置   最後から    セクタ サイズ タイプ
    /dev/nvme1n1p1      2048     534527    532480   260M EFI システム
    /dev/nvme1n1p2    534528     567295     32768    16M Microsoft 予約領域
    /dev/nvme1n1p3    567296  996020223 995452928 474.7G Microsoft 基本データ
    /dev/nvme1n1p4 996020224 1000214527   4194304     2G Windows リカバリ環境

    ディスク /dev/nvme0n1: 931.51 GiB, 1000204886016 バイト, 1953525168 セクタ
    Disk model: CT1000P3SSD8                            
    単位: セクタ (1 * 512 = 512 バイト)
    セクタサイズ (論理 / 物理): 512 バイト / 512 バイト
    I/O サイズ (最小 / 推奨): 512 バイト / 512 バイト
    ディスクラベルのタイプ: gpt
    ディスク識別子: 5931213C-E1AD-4F56-852E-CD0910926350

    デバイス       開始位置   最後から     セクタ サイズ タイプ
    /dev/nvme0n1p1     2048    2203647    2201600     1G EFI システム
    /dev/nvme0n1p2  2203648 1953521663 1951318016 930.5G Linux ファイルシステム

    ディスク /dev/sda: 7.28 TiB, 8001563222016 バイト, 15628053168 セクタ
    Disk model: WDC WD80EAZZ-00B
    単位: セクタ (1 * 512 = 512 バイト)
    セクタサイズ (論理 / 物理): 512 バイト / 4096 バイト
    I/O サイズ (最小 / 推奨): 4096 バイト / 4096 バイト
    ディスクラベルのタイプ: gpt
    ディスク識別子: 77E32BD1-6B1D-471A-A679-76000465B83E

    デバイス   開始位置    最後から      セクタ サイズ タイプ
    /dev/sda1      2048 15628052479 15628050432   7.3T Linux ファイルシステム
    ```
    - /dev/sda1をチェックの上マウントできることを確認する
    ```
    sudo fsck -c /dev/sda1
    sudo mount /dev/sda1 /mnt/WD-8TB
    ```
    - 再起動時にマウントされるように/etc/fstabを編集する
      - /dev/sda1のUUIDの確認
      ```
      sudo blkid /dev/sda1
      /dev/sda1: LABEL="WD-8TB" UUID="ba0ef62f-2e82-43c2-a1ee-8281606d3f89" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="d956e2f1-4266-486d-a80b-ca9adc67fb62"
      ```
      - /etc/fstabに以下を追加
      ```
      UUID=ba0ef62f-2e82-43c2-a1ee-8281606d3f89 /mnt/WD-8TB ext4 defaults 0 0
      ```
      - 再起動しマウントされていることを確認する

  - NextcloudをDockerで構築(PostgreSQL)
    - Reference: [NextcloudをDockerで構築(PostgreSQL)](https://qiita.com/sigma7641/items/aeefefba8a14032a0d7b)
    - Reference: [Docker Official Image](https://hub.docker.com/_/nextcloud)
    - 上記サイトに掲載されているdocker-compose.yamlを使う
    ```
    version: '2'
    
    services:
    postgres:
        image: postgres:16-bookworm
        volumes:
        - ./postgres_data:/var/lib/postgresql/data
        environment:
        POSTGRES_DB: nextcloud #postgresqlのdb名
        POSTGRES_USER: nextcloud #postgresqlのuser名
        POSTGRES_PASSWORD: P@55w0rd #postgresqlのpassword
    nextcloud:
        image: nextcloud:29
        environment:
        - POSTGRES_DB=nextcloud #上で設定したpostgresqlのdb名
        - POSTGRES_USER=nextcloud　#上で設定したpostgresqlのuser名
        - POSTGRES_PASSWORD=P@55w0rd #上で設定したpostgresqlのpassword
        - POSTGRES_HOST=postgres #PosetgreSQLを使う設定を行う
        - NEXTCLOUD_TRUSTED_DOMAINS=192.168.1.100 #サーバーのドメインを指定する。
        ports:
        - 8080:80
        volumes:
        - ./nextcloud_data:/var/www/html
        depends_on:
        - postgres
    ```
    - docker上でNextcloud・postgresqlを起動、停止後のイメージの消去に使用したコマンド
    ```
    mkdir {nextcloud_data,postgres_data}
    docker compose up -d
    docker compose down
    docker container ls -a
    docker images | awk 'NR>1 {print $3}' | xargs docker rmi
    sudo rm -rf {nextcloud_data,postgres_data}
    ```
    - http://localhost:8080 にアクセスし、管理者アカウントを作成する <br>
      <img width="308" alt="image" src="https://github.com/user-attachments/assets/143d08ce-eaaf-49f3-b653-f5573ae73471">

  - PhotoPrismをDockerで構築
    - Reference: [Setup Using Docker Compose](https://docs.photoprism.app/getting-started/docker-compose/)
    - 上記サイトの"Step 1: Configure"に従いdocker-compose.yamlをダウンロードし、下記の行を追加する
    ```
    "/mnt/WD-8TB/LS-Share/Pictures:/photoprism/originals/LS-Share" # *Additional* media folders can be mounted like this
    ```
    - 下記のディレクトリを作成後、起動する
    ```
    mkdir {nextcloud_data,postgres_data}
    docker compose up -d
    ```
    - ユーザーIDの管理
      - [User Management Commands](https://docs.photoprism.app/user-guide/users/cli/)


