> [[English|EN: Making your own charts]] • [[日本語|JA: 楽曲データを作る]]

# 楽曲データはどうやって作るの？
まずはChedSSFをインストールします。

## ChedSSFのインストール
1. ChedSSFのアーカイブをDiscordサーバーの #releases チャンネルからダウンロードする
2. そのファイルを任意の場所に解凍する

これでChedSSFのインストールが完了しました。次に、楽曲ファイルの作り方を見ていきましょう。

## 楽曲ファイルの始め方
1. ``StyleStar\Songs``フォルダーの中に、楽曲ファイルを入れるサブフォルダーを作る
2. 音源ファイル（OGG推奨、WAV・MP3対応）を入れる
   * その他に、アルバムアート（正方形）と、タイトルカード（312x96px）と、アーティストカード（312x36px）も使用できます。
3. ChedSSFを起動し、ファイル→譜面プロパティ を選択
4. タイトル・アーティスト・ノーツデザイナー（あなたの名義です）を入力し、先ほど入れた音源ファイルを参照する
5. オフセット（1拍目のタイミング）を設定
   * 一旦ここで[ArrowVortex](https://arrowvortex.ddrnl.com/ "ダウンロード")のオフセット検出機能を使ってみると簡単です。
6. 楽曲フォルダーに、CHSファイルを保存（Ctrl+S）する
   * このCHSファイルは、譜面の設計図のようなもので、一度消してしまうと譜面の編集ができなくなります。

これで譜面の編集が始められます。これをStyleStarで遊べるようにするには、エクスポートが必要です。

> **関連記事** [[JA: ChedSSFの使い方]], [[JA: 譜面作成のガイドライン]]

## 譜面ファイルのエクスポート
1. ファイル→エクスポート を選択
2. 必要な情報を入力
   * CHSファイルを作成した時に入力した情報も、入れ直さなければなりません。
3. 楽曲フォルダーに、SSFファイルをエクスポートする
   * 最終的には、ディレクトリーはこうなっているはずです。\
:open_file_folder: StyleStar\
├:video_game: StyleStar.exe\
└:open_file_folder: Songs\
　└:open_file_folder: 楽曲\
　　├:musical_note: * 音源.OGG (MP3, WAV)\
　　├:pencil: * プロジェクト.CHS\
　　├:notebook_with_decorative_cover: * [譜面.SSF](./JA:-SSF形式の仕様)\
　　├:framed_picture: ジャケット.PNG (JPG)\
　　├:framed_picture: タイトルカード.PNG\
　　├:framed_picture: アーティストカード.PNG\
　　└:bookmark_tabs: [メタデータ.SSI](./JA:-SSI形式の仕様)\
\* 必須

一つの曲に複数の譜面を入れるには、SSIファイルが必要ですが、これは[また違うところ](./JA:-SSI形式の仕様)で説明します。