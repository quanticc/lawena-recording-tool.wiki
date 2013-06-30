I know some people have trouble when rendering that might be cause if the video is not synchronized with the audio. Well, it's easy to fix.

First to all, we need [VirtualDub](http://www.virtualdub.org/), and lawena, obviously.
Assuming you know how to record with lawena, go to step 1 (if you don't know how, go to [Instructions](https://github.com/iabarca/lawena-recording-tool/wiki/Instructions)).

*  Open lawena and select the frame rate (FPS)
![1](http://i.imgur.com/RDGq2QW.jpg)

Start TF2 and Record your frags.
When you finish, go to your movies folder, you'll see a lot of .tga files, we need to convert these files to a video.

![2](http://i.imgur.com/EHDx06P.png)

*  Open virtualdub (VirtualDub.exe)

![3](http://i.imgur.com/HXsMzKU.jpg)

*  Go to **File>Open** video file, and select the first file of the sequence (Ex: a1_0000.tga, b2_0000.tga)

![4](http://i.imgur.com/9BFk1YU.jpg)

*  When VirtualDub finishes, we need to select the audio file, go to **Audio>Audio** from other file...

![5](http://i.imgur.com/qjeFEcG.jpg) 

And select the file of your sequence (Ex: a1_0000.tga = a1_.wav, b2_0000.tga = b2_.wav)

![6](http://i.imgur.com/ViXkz40.jpg)

* Then, go to Video>Frame rate.

![7](http://i.imgur.com/Oix2eVQ.jpg)

And select the option _Change so video and audio..._ Like the image, and hit OK.

![8](http://i.imgur.com/AzkgTII.jpg)

_Note: The value depends of your settings._

* Now you can render, I recommend rendering as uncompressed AVI file (if you want to change this, go to **video>compression**)

![9](http://i.imgur.com/5KAFCy1.jpg)

Now, wait until it's finished.

![10](http://i.imgur.com/iOGuEkH.jpg)