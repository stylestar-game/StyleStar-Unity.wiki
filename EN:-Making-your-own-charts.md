> [[English|EN: Making your own charts]] • [[日本語|JA: 楽曲データを作る]]

# How do I *make* my own song data?
First, install ChedSSF.

## Installing ChedSSF
1. Download the ChedSSF archive from #releases in the Discord server
2. Extract the archive on any folder

You’ve just finished installing ChedSSF. Now let’s initialize your song file.

## Initializing song data
1. Create a subfolder for your song inside ``StyleStar\Songs``
2. Put a sound file in there (OGG is recommended; WAV and MP3 are also supported)
   * In addition, you may include album art (square), a title card (312×96px), and an artist card (312×36px).
3. Open ChedSSF, and select __File → Chart Properties__
4. Input the title, artist, and notes designer (That’s you), and locate the sound file you just added
5. Set the offset (timing of the first beat)
   * You can easily find the offset using [ArrowVortex’s](https://arrowvortex.ddrnl.com/ "Download") “Find BPM” function.
6. Save (Ctrl+S) a CHS file in the song folder
   * This CHS file is like a blueprint for your chart. If you delete this, you can no longer edit the chart.

You can start writing your chart. In order to make StyleStar read the chart, you need to export it.

> See also: **[[EN: How to Use ChedSSF]]**, **[[EN: Charting Guidelines]]**

## How to export song data
1. Select __File → Export__
2. Input the necessary data
   * You have to input the same data you provided when you initialized the song data.
3. Export the SSF file into the song folder

   * After everything is done your directory structure should look like this.\
:open_file_folder: StyleStar\
├:video_game: StyleStar.exe\
└:open_file_folder: Songs\
　└:open_file_folder: Song\
　　├:musical_note: * song.OGG (MP3, WAV)\
　　├:pencil: * project.CHS\
　　├:notebook_with_decorative_cover: * [song.SSF](./EN:-SSF-Format-Specifications)\
　　├:framed_picture: jacket.PNG (JPG)\
　　├:framed_picture: title card.PNG\
　　├:framed_picture: artist card.PNG\
　　└:bookmark_tabs: [metadata.SSI](./EN:-SSI-Format-Specifications)\
\* required

To add multiple charts to one song, you need an SSI file, but this will be explained [on another occasion](./EN:-SSI-Format-Specifications).