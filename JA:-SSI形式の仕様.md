> [[English|EN: SSI format specifications]] • [[日本語|JA: SSI形式の仕様]]

# StyleStar Info (.SSI) 形式の仕様

SSIファイルは、曲についてのメタデータを、譜面同士で共有できるように定義します。

* `#TITLE "ほげほげ"`
    * **必須** 曲のタイトル。
* `#ARTIST "山田太郎"`
    * **必須** 曲のアーティスト。
* `#DESIGNER "山田花子"`
    * 譜面製作者の名義。譜面がすべて同じ人によって製作された場合のみ使用。
* `#SONGID ""`
    * *使用されていない*
* `#WAVE "audio.ogg"`
    * **必須** 音源ファイルへの相対リンク。
* `#WAVEOFFSET 0`
    * **必須** 一拍目のタイミング。単位は秒。一拍目を遅らせるには正の値を設定。
* `#JACKET "jacket.png"`
    * アルバムアート。
* `#COLORFORE #f9508f`
* `#COLORBACK #212442`
* `#COLORACCENT #5fdcfb`
    * [[曲のイメージカラー|JA: 楽曲のイメージカラー]]。ゲームの要素を色替えできます。（COLORFORE=前景、COLORBACK=背景、COLORACCENT=アクセント）
* `#TITLECARD "title.png"`
    * 定義された場合、タイトルのテキストを画像に差し替える。312×96px。
* `#ARTISTCARD "artist.png"`
    * 定義された場合、アーティストのテキストを画像に差し替える。312×36px。
* `#CHART chart0.ssf`
* `#CHART chart1.ssf`
* `#CHART chart2.ssf`
    * 最大3つの譜面へのリンク。`#PLAYLEVEL`が被ってはいけない。