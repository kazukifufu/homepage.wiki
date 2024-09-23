### 2024/9/1
参照したサイト

- [自分で作ったWebページをインターネット上に公開しよう！](https://prog-8.com/docs/github-pages)
- [クロノドライブのHTML辞典](https://html-coding.co.jp/annex/dictionary/html/img/)
- [【初心者向け】Jekyllで始める静的サイトの生成方法や使い方をわかりやすく解説](https://jitera.com/ja/insights/33597)<br>
     Jekyll（ジキル）は、静的サイトジェネレータの一種で、Rubyで開発されています

<br>
公開ベージのURL: https://kazukifufu.github.io/homepage/

以下の条件に合うイラストを描いてください Powered by DALL E3
- 木目調の机の上に、ペンとノートとノートパソコンがある
- 机の脇に本棚がある
- 机の正面には壁があり、壁には"道具としてのIT"という文字が書かれている
- 部屋の窓からは青い空と海が見える

上記で作成したイラストにサイトのタイトルをGoogleのスライドで作成
https://docs.google.com/presentation/d/1zh2OB5jRv5kSkjzOFaGSpQdGPtDw29dR6vwjrvNZg8I/edit?usp=drive_link

Ubuntuのスクリーンショットアプリで該当部分を切り抜き pngファイルとして保存


### 2024/9/14
- MacでiTunesバックアップデータを外付けディスクに保管するための設定の確認
  - iTunesのバックアップデータ保存先ディレクトリは、/Users/ユーザー名/Library/Application Support/MobileSync/Backup
  - 外付けディスクのマウント先の確認 (mountコマンド)
    - 例 /dev/disk5s1 on /Volumes/EXT-500GB (apfs, local, nodev, nosuid, journaled, noowners)
  - 保存先ディレクトリと外付けディスクのディレクト間にソフトシンボリックリンクを作成する
    - 例 sudo ln -s /Volumes/EXT-500GB/Backup /Users/kazukif/Library/Application\ Support/MobileSync/Backup

- Ubuntu 24.04.1導入の準備
  - 下記のサイトからisoイメージをダウンロード
    - https://ubuntu.com/download/desktop
      - ubuntu-24.04.1-desktop-amd64.iso
  - ダウンロードしたisoをUSBメモリ(今回は、32GBのものを使用)に書き込む
    - balenaEtcherをhttps://etcher.balena.io/#download-etcherからDownloadし、MacにInstall
    - Etcherを起動し、画面に従いisoをUSBメモリへ書き込み
  - PCのUSB3対応ポートにUSBメモリを挿入し、USBメモリから起動
    - これまでUbuntu22.04.4が導入されていたSSDをFormatして導入する方針として

### 2024/9/15
- Ubuntu 24.04.1導入後の課題(Grubブートローダーに登録されているUbuntu22.04.4のエントリーを事前に削除しなかったため課題発生と認識)
  - Ubuntu 24.04.1導入後、起動時にGrubブートローダのプロンプトが表示され、exitで抜けない限り次に進めない状況が発生
  - Ubuntu 24.04.1のbootパーティションを削除後も状況が同じである
  - 仮説: Ubuntu 22.04時のGrubブートローダが残り悪さをしている
    - Ubuntu 22.04時のGrubブートローダの削除方法を調査
      - https://guminote.com/archives/313
    - Ubuntu 22.04時のGrubブートローダの削除
      - DualBootの裏にWindows11が導入されていたため、Windows11起動後、上記URLの"Windowsから消す方法"の説明に従い対応
        - 文字ドライブとしてZを割り当てたあと、該当ディレクトリへのcdで権限不足となったが、プロンプトを管理者権限で実施することで後工程のコマンド実行が可能であった
        - 記載のステップ実行後、再起動するとGrubブートローダのプロンプトは表示されることなくWindows11の起動が開始された
    - 仮説に基づく対応で解決
- Ubuntu 24.04.1導入のやり直し
  - PC起動時に起動メニューが表示されるまで、キーボードのPF7を連続して押す
  - 起動メニューの中からUSBメモリーを選択するとUbuntuが起動してくる
  - Install Ubuntuを選択し導入を進める
    - 導入時のそれぞれのパネルでの選択の状況はリンク先に記載
  - 無事にGrubブートローダーの設定も含め、想定していた形(Grubブートローダーを最初に起動し、この画面からUbuntuの起動/Windows Boot Managerの選択を行う)となった

- はてなブログ(https://hatena.blog)の位置付けをどうするか
  - kazukifuの日記(https://kazukifu.hatenablog.com/)としてのコンテンツが残っている
  - 下書きや個人的なメモはGithub Wikiで管理、公開するものははてなブログで管理

- Ubuntu 24.04.1のキーボード配列を日本語にしているが
  - コンソールログインの場合は、日本語キーボード配列が認識されている
  - sshリモートログインの場合は、日本語キーボード配列が認識されている
  - xrdpリモートログインの場合は、英語キーボード配列になっている?
  - xrdpでクライアントのキーボード種別を認識させる方法 (https://tamapoco.com/archives/6260)
  - /var/log/xrdp.logで、Microsoft Remote Desktop(Mac版)からアクセスした時に渡される情報を確認
    ```
      [20240915-15:31:01] [INFO ] Socket 12: AF_INET6 connection received from ::ffff:10.0.3.1 port 61014
      [20240915-15:31:01] [INFO ] Using default X.509 certificate: /etc/xrdp/cert.pem
      [20240915-15:31:01] [INFO ] Using default X.509 key file: /etc/xrdp/key.pem
      [20240915-15:31:01] [INFO ] Security protocol: configured [SSL|RDP], requested [SSL|HYBRID|HYBRID_EX|RDP], selected [SSL]
      [20240915-15:31:22] [INFO ] Connected client computer name: KazukinoMacBook
      [20240915-15:31:22] [WARN ] Received [MS-RDPBCGR] TS_UD_HEADER type 0xc006 is unknown (ignored)
      [20240915-15:31:22] [WARN ] Received [MS-RDPBCGR] TS_UD_HEADER type 0xc00a is unknown (ignored)
      [20240915-15:31:22] [INFO ] xrdp_load_keyboard_layout: Keyboard information sent by the RDP client, keyboard_type:[0x04],       keyboard_subtype:[0x00], keylayout:[0x00000000]
      [20240915-15:31:22] [INFO ] xrdp_load_keyboard_layout: model [] variant [] layout [us] options []
      [20240915-15:31:22] [INFO ] TLS connection established from ::ffff:10.0.3.1 port 61014: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384
      [20240915-15:31:22] [INFO ] xrdp_caps_process_pointer: client supports new(color) cursor
      [20240915-15:31:22] [INFO ] xrdp_process_offscreen_bmpcache: support level 0 cache size 0 MB cache entries 0
      [20240915-15:31:22] [INFO ] xrdp_caps_process_codecs: nscodec, codec id 1, properties len 3
      [20240915-15:31:22] [WARN ] Cannot find keymap file /etc/xrdp/km-00000000.ini
      [20240915-15:31:22] [WARN ] Cannot find keymap file /etc/xrdp/km-00000000.ini
      [20240915-15:31:22] [INFO ] Loading keymap file /etc/xrdp/km-00000409.ini
      [20240915-15:31:22] [WARN ] local keymap file for 0x00000000 found and doesn't match built in keymap, using local keymap file
      [20240915-15:31:22] [INFO ] connecting to sesman on 127.0.0.1:3350
      [20240915-15:31:23] [INFO ] xrdp_wm_log_msg: sesman connect ok
      [20240915-15:31:23] [INFO ] sesman connect ok
      [20240915-15:31:23] [INFO ] sending login info to session manager. Please wait...
      [20240915-15:31:23] [INFO ] xrdp_wm_log_msg: login successful for user kazukif on display 10
      [20240915-15:31:23] [INFO ] login successful for user kazukif on display 10
      [20240915-15:31:23] [INFO ] loaded module 'libxup.so' ok, interface size 10296, version 4
      [20240915-15:31:23] [INFO ] started connecting
      [20240915-15:31:23] [INFO ] lib_mod_connect: connecting via UNIX socket
      [20240915-15:31:23] [INFO ] lib_mod_log_peer: xrdp_pid=7838 connected to X11rdp_pid=7843 X11rdp_uid=1000 X11rdp_gid=1000 client_ip=::ffff:10.0.3.1 client_port=61014
      [20240915-15:31:23] [INFO ] connected ok
    ```

### 2024/9/19
- nextcloudをdockerで稼働できたため、NAS上のファイルの移行を開始した
  - 移行後のファイルをFessによる検索対象にしたため、以下のコマンドでファイルタイプとサイズの確認を実施
  ```
  sudo find "/mnt/WD-8TB/nextcloud/data/admin/files/Documents" -type f ! -name "*.pdf"
  sudo find "/mnt/WD-8TB/nextcloud/data/admin/files/Documents" -type f -size +100M
  ```
  - "Documents/President_MagazineOnline"のディレクトリをコピーするときに、ファイル名が長すぎるというエラーが表示された

### 2024/9/21-2024/9/23
- 上記方針でファイルの移行を開始したが、ファイル名の長さの課題の他にも一部のファイルのコピーでエラーが発生する・エラーの原因がメッセージ等から探れない等々の問題が発生した
- どのロケーションのデータをマスターにする等の方針を見直すことにした。以下が見直し後の方針である
  - Fessの全文検索対象　のファイルは、/mnt/WD-8TB/info-shelf/Documents_forFess に配置する
  - Fessの全文検索対象外のファイルは、/mnt/WD-8TB/info-shelf/Documents_noFess に配置する。今後Fessの全文検索の対象にする場合はファイルを移動させる
  - /mnt/WD-8TB/info-shelf をDocumentsのマスターとする
  - /mnt/WD-8TB/nextcloudは、nextcloud上から保存したテンポラリーファイルの置き場とする
  - Documents以外のファイルのマスターは、/mnt/WD-8TB/LS-Share とする
  - NAS-LS-6TB(BUFFALO LinkStation LS210D)上のファイルは、バックアップとする
  - /etc/groupのwww-dataにkazukifを追加し、nextcloudで操作できるように関連ディレクトリの権限を変更
  ```
  sudo chown -R www-data:www-data /mnt/WD-8TB/info-shelf
  sudo chown -R www-data:www-data /mnt/WD-8TB/LS-Share
  sudo chmod -R g+w /mnt/WD-8TB/info-shelf
  sudo chmod -R g+w /mnt/WD-8TB/LS-Share
  ``` 
- /mnt/WD-8TB/Timemachineと/mnt/WD-8TB/VirtualBoxVMsは移行先を検討中 <br>
- 開発したプログラム等をGitを使って管理することで端末が変わっても移行等が不要にしたい
  - Gitの初期設定
  ```
  git config --global user.name kazukifufu   (globalオプション: ホームディレクトリの.gitconfigに設定が保存される)
  git config --global user.email xxxxx@gmail.com
  git config --global init.defaultBranch master   (Git Version2.28以降)
  git config --list
  git config user.name
  git config --global --unset user.name  (user.nameの設定を削除したい場合)
  ```
  - Gitローカルリポジトリの作成
  ```
  git init   (Git管理の対象外にするファイルがある場合は、.gitignore に指定する)
  ```
  - その他のコマンド
  ```
  git add
  git commit
  git rm
  git checkout
  git reset
  git status
  git diff
  git log
  ```
  - Gitで管理するディレクトリを、~/Git_homework とする
  - GitHub kazukifufu/homework

  - GitHubに公開鍵を設定する
    - SSH Keyの作成
      - Ref:[気付けばssh-keygen -t の後にrsaでなくed25519と打つことが推奨されていた](https://tech.asahi.co.jp/posts/20231005-bbf6)
      - Ref:[新しい SSH キーを生成して ssh-agent に追加する](https://docs.github.com/ja/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
    ```
    ssh-keygen -t ed25519 -C "your_email@example.com"
    ```

