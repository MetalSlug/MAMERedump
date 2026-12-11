# MAME Redump 0.290 (WIP)

The aim of the MAME-Redump project is to convert Redump datasets into space-efficient formats, such as the CHD format. GameCube and Wii datasets have been converted into the NKit2-RVZ format (using zstd-19-128k compression).
All CHDs from the MAME software lists, as well as the majority of the TOSEC collection, are integrated or included. MAME CHDs that do not align with the latest version of CHDMAN must be recompressed, as MAME utilizes outdated hash values.

Another objective is to perform deduplication and determine the extent of the overlap between the three datasets.

The project leverages track information stored within the CHD files to cross-reference it with Redump data. For GameCube and Wii games, this matching process is currently based solely on the title.

The software used to extract track information and merge the datasets is not yet publicly available.

# Attention / Disclaimer

- Use this at your own risk
- Backup your files before using any of the files provided here

# Deduplication

This project now employs a variety of methods to deduplicate TOSEC, MAME, and Redump. In some instances, converting Redump data back into the TOSEC format is not possible without the use of additional tools. However, the duplicated data is entirely identical, typically differing only in terms of offsets or file formats.

The following methods are used:
- Direct SHA1 comparison when the track data are completely identical
- Wave SHA1 matching. CHDs do not store a wave header. The MAMERedump scan data contains the wave data sha1 checksum and this can be used to match tosec dumps in wave format.
- Audio offset matching. The MAMERedump scan data includes the audio offset, length, and SHA1 checksum. For this purpose, all leading and trailing zeros are removed. This allows for the reconciliation of the discrepancies in audio offsets between Redump and TOSEC.
- Data SHA1 matching. MAMERedump scan data includes a data checksum for each track, with header data stripped away. This allows for the comparison of different formats, such as 2352 and 2048.
- Raw Data SHA1 matching. MAMERedump scan data includes a checksum that encompasses all tracks. This allows Redump dumps to be matched against TOSEC dumps, which do not use a split-track format.
- Parent Clone sets. To further reduce storage requirements, parent clone sets can be used, which group together similar titles or variants. These CHDs reuse as many "hunks" as possible from the parent CHD.

# Folders in this repository

MAME Redump
- Redump CHD files (sha1 from chd header - combined raw+meta SHA1)

MAME Redump / MAME
- Exclusive MAME CHD files (sha1 from chd header - combined raw+meta SHA1)

MAME Redump / Missing 
- Missing Redump Games

MAME Redump / Parent Clone 
- Parent Clone Set with Scripts

MAME Redump / Tosec
- Exclusive TOSEC CHD files (sha1 from chd header - combined raw+meta SHA1)

# Additional Metadata

MAME Software List CHDs (merged)
- All MAME SW CHDs with additional track and checksum information

Additional Redump CHDs
- Redump CHDs which are not included in MAME SW CHDs

GDI Files
- GDI Files (since redump.info no longer provides GDI files)
  
# Building CHDs

Most of the CHDs are builded with chdman 0.233 but you should use any version that creates V5 CHDs with the same metadata.
Metadata is different if you use cue, gdi or iso. 
Use the createcd command for cue and gdi files. 
For iso images use createdvd command. PSP ISOs should have a hunksize of 2048 (-hs 2048).
You can find scripts in the metadata folder for windows.

Following Sets use GDI Files as source
- Arcade - Namco - Sega - Nintendo - Triforce
- Arcade - Sega - Chihiro
- Arcade - Sega - Naomi
- Arcade - Sega - Naomi 2
- Sega - Dreamcast  

Following Sets contains ISO Files
- Apple - Macintosh
- Arcade - Konami - e-Amusement
- Arcade - Konami - FireBeat
- Arcade - Namco - System 246
- Arcade - Sega - Lindbergh
- Arcade - Sega - RingEdge
- Arcade - Sega - RingEdge 2
- IBM - PC compatible
- Sony - PlayStation 2
- Sony - PlayStation Portable
- VM Labs - NUON
- ZAPiT Games - Game Wave Family Entertainment System

# RomVault Settings

![RomVault Settings](/Romvault.png?raw=true "RomVault Settings")

- Use Scan Quick (Headers Only) for faster scans (right mouse button context menu).

# Status

|Redump												|Version   |Have					|MIA		|Uncompressed	|CHD Size	|P/C Size	|
|---------------------------------------------------|----------|------------------------|-----------|-------|-----------|-----------|
**3DO Interactive Multiplayer**|2026-11-25|669|0|321 GB|188 GB|156 GB (123)
**Acorn - Archimedes**|2026-11-15|79|0|32 GB|16 GB|
Apple - Macintosh|2026-11-26|1346|190|1,03 TB|742 GB|713 GB (31)
**Apple - Pippin**|2026-11-26|34|0|16 GB|6 GB|
**Arcade - Funworld - Photo Play**|2026-10-23|17|0|10 GB|5 GB|
**Arcade - Incredible Technologies - Eagle**|2026-10-23|7|0|4 GB|3 GB|
Arcade - Konami - e-Amusement|2026-10-23|27|22|31 GB|26 GB|
**Arcade - Konami - FireBeat**|2026-10-23|10|0|15 GB|8 GB|7 GB (1)
**Arcade - Konami - System 573**|2026-10-23|44|0|11 GB|8 GB|8 GB (1)
Arcade - Konami - System GV|2026-10-23|2|1|985 MB|641 MB|321 MB (1)
**Arcade - Namco - Sega - Nintendo - Triforce**|2026-11-20|22|0|24 GB|7 GB|5 GB (9)
**Arcade - Namco - System 246**|2026-10-23|11|0|25 GB|6 GB|
Arcade - Sega - Chihiro|2026-10-23|17|2|19 GB|11 GB|9 GB (5)
Arcade - Sega - Lindbergh|2026-10-23|69|2|184 GB|175 GB|155 GB (10)
**Arcade - Sega - Naomi 2**|2026-10-29|13|0|14 GB|3 GB|2 GB (3)
Arcade - Sega - Naomi|2026-11-25|34|18|38 GB|4 GB|4 GB (5)
Arcade - Sega - RingEdge 2|2026-11-16|36|9|166 GB|166 GB|
Arcade - Sega - RingEdge|2026-10-26|28|27|127 GB|126 GB|
**Arcade - TAB-Austria - Quizard**|2026-10-23|10|0|3 GB|1 GB|
Arcade|2026-10-23|461|169|1 TB|865 GB|840 GB (35)
Atari - Jaguar CD Interactive Multimedia System|2026-10-23|35|5|10 GB|6 GB|6 GB (6)
*Audio CD*|2026-11-27|758|7184|376 GB|217 GB|
Bandai - Playdia Quick Interactive System|2026-10-23|37|1|24 GB|18 GB|
**Commodore - Amiga CD**|2026-11-24|605|0|348 GB|210 GB|209 GB (3)
**Commodore - Amiga CD32**|2026-10-23|208|0|47 GB|24 GB|24 GB (5)
**Commodore - Amiga CDTV**|2026-10-23|65|0|18 GB|10 GB|10 GB (2)
**Datel - PlayStation Cheat Device Updates**|2026-10-23|34|0|8 GB|579 MB|
Fujitsu - FM Towns series|2026-11-15|947|2|300 GB|136 GB|136 GB (2)
**Handheld - Mattel - Fisher-Price iXL**|2026-10-23|26|0|3 GB|2 GB|2 GB (2)
Handheld - Microsoft - Pocket PC|2026-11-24|80|2|15 GB|12 GB|
Handheld - Palm OS|2026-11-15|159|3|19 GB|14 GB|
IBM - PC compatible|2026-11-27|53491|8984|64,27 TB|56,11 TB|56,08 TB (94)
**Mattel - HyperScan**|2026-11-20|8|0|1 GB|505 MB|294 MB (3)
**Memorex - Visual Information System**|2026-10-23|72|0|17 GB|8 GB|8 GB (1)
~~Microsoft - Xbox 360~~|2026-11-26|0|3747|||
~~Microsoft - Xbox~~|2026-11-25|0|2691|||
**NEC - PC Engine CD & TurboGrafx CD**|2026-11-15|551|0|238 GB|123 GB|104 GB (94)
**NEC - PC-88 series**|2026-10-23|4|0|2 GB|842 MB|555 MB (1)
NEC - PC-98 series|2026-11-26|143|2|32 GB|17 GB|17 GB (2)
**NEC - PC-FX**|2026-10-23|79|0|44 GB|30 GB|
**Nintendo - GameCube**|2026-11-26|2022|0|2,68 TB|1,49 TB|
Nintendo - Wii|2026-11-26|3781|1|16,28 TB|5,89 TB|
Philips - CD-i|2026-11-29|2436|9|1,21 TB|733 GB|691 GB (174)
Photo CD|2026-11-26|250|72|98 GB|47 GB|47 GB (8)
Sega - Dreamcast|2026-11-27|1517|4|1,59 TB|613 GB|560 GB (224)
**Sega - Mega-CD - Sega CD**|2026-11-23|549|0|237 GB|127 GB|
**Sega - Prologue 21 Multimedia Karaoke System**|2026-10-23|30|0|19 GB|17 GB|
Sega - Saturn|2026-11-25|2452|12|1 TB|615 GB|
Sharp - X68000|2026-11-01|30|2|12 GB|6 GB|
**SNK - Neo Geo CD**|2026-11-16|113|0|60 GB|31 GB|28 GB (9)
Sony - PlayStation 2|2026-11-27|11841|5|25,63 TB|15,46 TB|9,83 TB (4863)
*Sony - PlayStation 3 (Decrypted)*|2026-03-16|298|4183|2,29 TB|1,97 TB|1,09 TB (183)
Sony - PlayStation Portable|2026-11-19|3539|7|3,10 TB|2,10 TB|1,47 TB (1626)
Sony - PlayStation|2026-11-27|10975|11|4,61 TB|2,57 TB|
**Tomy - Kiss-Site**|2026-10-23|30|0|3 GB|3 GB|
VM Labs - NUON|2026-10-23|9|2|12 GB|8 GB|
**VTech - V.Flash & V.Smile Pro**|2026-11-12|51|0|23 GB|9 GB|
**ZAPiT Games - Game Wave Family Entertainment System**|2026-10-30|17|0|53 GB|50 GB|
Total||100178|27369|127,65 TB|90,90 TB|83,50 TB (7526)


|MAME|Exclusive|Matched|Exclusive Size|Matched Size|
|---------|---------|-------|--------------|------------|
~3DO Interactive Multiplayer~|0|5||2 GB
Apple - Macintosh|20|0|3 GB|
**Apple - Pippin**|61|30|14 GB|6 GB
**Arcade**|475|68|152 GB|19 GB
**Commodore - Amiga CD**|1|21|16 MB|5 GB
**Commodore - Amiga CD32**|6|126|993 MB|11 GB
**Commodore - Amiga CDTV**|20|112|4 GB|11 GB
**Fujitsu - FM Towns series**|25|944|6 GB|137 GB
**IBM - PC compatible**|306|310|60 GB|64 GB
**NEC - PC Engine CD & TurboGrafx CD**|481|23|103 GB|4 GB
~NEC - PC-88 series~|0|4||842 MB
**NEC - PC-98 series**|112|181|24 GB|26 GB
**NEC - PC-FX**|1|15|5 MB|5 GB
**Philips - CD-i**|10|681|2 GB|170 GB
~Photo CD~|0|2||363 MB
**Sega - Dreamcast**|42|693|14 GB|292 GB
**Sega - Mega-CD - Sega CD**|22|524|5 GB|117 GB
**Sega - Saturn**|1342|1194|338 GB|308 GB
**SNK - Neo Geo CD**|3|107|445 MB|29 GB
**Sony - PlayStation**|605|2548|137 GB|633 GB
~Tomy - Kiss-Site~|0|30||3 GB
~VM Labs - NUON~|0|8||5 GB
~VTech - V.Flash & V.Smile Pro~|0|33||6 GB
Total|3532|7659|862 GB|1,81 TB


|TOSEC ISO|Missing|Exclusive|Matched|Exclusive Size|Matched Size|
|---------|-------|---------|-------|--------------|------------|
**3DO Interactive Multiplayer**|9|637|33|155 GB|6 GB
**Acorn - Archimedes**|0|1|7|323 MB|2 GB
**Apple - Macintosh**|21|38|1|51 GB|129 MB
Apple - Pippin|0|14|0|2 GB|
~Arcade - Incredible Technologies - Eagle~|0|0|1||269 MB
**Arcade - Konami - System 573**|0|4|5|283 MB|619 MB
Arcade - Namco - Sega - Nintendo - Triforce|0|10|0|3 GB|
Arcade - Sega - Chihiro|0|11|0|7 GB|
Arcade - Sega - Naomi 2|0|17|0|4 GB|
Arcade - Sega - Naomi|0|48|0|6 GB|
**Arcade**|3|91|9|20 GB|1 GB
Atari - Jaguar CD Interactive Multimedia System|16|14|0|3 GB|
**Bandai - Playdia Quick Interactive System**|0|22|17|11 GB|9 GB
**Commodore - Amiga CD**|5|449|413|134 GB|159 GB
**Commodore - Amiga CD32**|4|498|85|46 GB|3 GB
**Commodore - Amiga CDTV**|3|166|50|20 GB|7 GB
**Fujitsu - FM Towns series**|0|28|2|5 GB|49 MB
**IBM - PC compatible**|1477|117|368|32 GB|656 GB
~Mattel - HyperScan~|0|0|7||396 MB
**Memorex - Visual Information System**|0|19|48|2 GB|6 GB
**NEC - PC Engine CD & TurboGrafx CD**|2|157|279|34 GB|62 GB
**NEC - PC-FX**|4|70|1|25 GB|408 MB
**Nintendo - GameCube**|0|83|500|74 GB|680 GB
**Philips - CD-i**|6|77|589|22 GB|144 GB
**Sega - Dreamcast**|476|820|903|328 GB|386 GB
**Sega - Mega-CD - Sega CD**|3|482|464|101 GB|109 GB
**Sega - Saturn**|10|322|270|82 GB|74 GB
**SNK - Neo Geo CD**|7|257|3|77 GB|4 MB
**Sony - PlayStation 2**|124|21|329|3 GB|1,04 TB
**Sony - PlayStation Portable**|85|278|423|55 GB|79 GB
**Sony - PlayStation**|128|74|57|8 GB|17 GB
~Tomy - Kiss-Site~|0|0|19||2 GB
~VM Labs - NUON~|0|0|4||3 GB
~VTech - V.Flash & V.Smile Pro~|0|0|9||2 GB
~ZAPiT Games - Game Wave Family Entertainment System~|0|0|15||46 GB
Total|2383|4825|4911|1,28 TB|3,44 TB
