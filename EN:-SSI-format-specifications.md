> [[English|EN: SSI format specifications]] • [[日本語|JA: SSI形式の仕様]]

# StyleStar Info (.SSI) Format Specifications

The SSI file contains song-specific metadata that should be common between individual charts.

* `#TITLE "Lorem Ipsum"`
    * **Required:** The title of the song.
* `#ARTIST "John Doe"`
    * **Required:** The artist of the song.
* `#DESIGNER "Jane Doe"`
    * The chart author. Only use if all charts are by the same author.
* `#SONGID ""`
    * *Unused*
* `#WAVE "audio.ogg"`
    * **Required:** A relative link to the music file.
* `#WAVEOFFSET 0`
    * **Required:** The timing of the first beat, in seconds. Set to positive to delay the first beat.
* `#JACKET "jacket.png"`
    * The album art.
* `#COLORFORE #f9508f`
* `#COLORBACK #212442`
* `#COLORACCENT #5fdcfb`
    * [[Song-specific colors|EN: Song colors]]. Recolors certain game elements.
* `#TITLECARD "title.png"`
    * If present, replaces the default title text in the menu with an image. Must be 312×96px.
* `#ARTISTCARD "artist.png"`
    * If present, replaces the default artist text in the menu with an image. Must be 312×36px.
* `#CHART chart0.ssf`
* `#CHART chart1.ssf`
* `#CHART chart2.ssf`
    * Links to up to 3 individual charts. They must not have the same `#PLAYLEVEL`.