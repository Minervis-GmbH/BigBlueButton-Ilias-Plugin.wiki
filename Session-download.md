Since Release 2.0 of ILIAS BigBlueButton Plugin, there is a feature which allows to download sessions in MPEG4-Format.
For this to work, the BBB-Server should be extended with a postscript, which assembles a video from:
* shared audio and webcams videos
* presented slides with whiteboard actions(text and drawing), cursor movements and zooming
* screensharing
* captions

Note that MPEG4 is not a free format and you may need to first obtain a license to use this script on your BBB-server

## Installation
The script to post-process videos can only be installed by the  administrator with full access to the BBB-Server. 
Please check [bbb-video-download](https://github.com/tilmanmoser/bbb-video-download) for a detailed installations manual.