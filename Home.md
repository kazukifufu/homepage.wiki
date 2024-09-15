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

https://ubuntu.com/download/desktop
ubuntu-24.04.1-desktop-amd64.iso

  - balenaEtcherのDownloadとInstall
    https://etcher.balena.io/#download-etcher

32GBのUSBを使用


### 2024/9/15
- Ubuntu 24.04.1導入後の課題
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
