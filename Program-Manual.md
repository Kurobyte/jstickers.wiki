# Quick Guide #
![](https://kuroscript.files.wordpress.com/2015/10/jstickers-tuto.png)

In order to use it, you must download the package for your system.
If it's Linux you **must** give execution permisions to: `stickers, nwjc` and `apng2gif`

# Downloading Stickers #

To download stickers you *must provide the Sticker ID to the aplication*, in order to find-it you can search in the [Line Store](https://store.line.me/stickershop/home/general/):

The ID can be found in the URL of a sticker.

![](http://i816.photobucket.com/albums/zz88/Doumekxkai/2016-01-27_11-46-16_zpsduaflpqy.png)

Other way is search in this [website](http://wish.cat2.me/) `http://wish.cat2.me/` and grab the number in the green box.

![](http://i816.photobucket.com/albums/zz88/Doumekxkai/2016-01-27_11-05-12_zpsjokw1vb2.png)

# Audio Stickers Preview #
In **Linux** and **MAC** you have to provide `ffmpegsumo.so` library to the aplication to be able to preview the audio. 
(*If you don't do it, this won't affect to the program work, just you couldn't play the preview*)

You can follow this in order to find the library. (Extracted from the nw.js Wiki)

## Linux ##

The directory location may vary according to the Linux distribution you are using. Under Ubuntu, it's located at `/opt/google/chrome`. Copy `libffmpegsumo.so` to the aplication folder.

## Mac ##

Head to your Applications folder and right-click on Google Chrome. Select Show Package Contents and navigate to Versions > Most recent # > Framework > Libraries.

Copy `ffmpegsumo.so` to `stickers.app/Contents/Frameworks/nwjs Framework.framework/Libraries/`.