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
