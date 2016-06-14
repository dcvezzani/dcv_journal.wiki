https://gist.github.com/dergachev/4627207

E.g.,
```
ffmpeg -i change-font-name.mov -s 600x400 -pix_fmt rgb24 -r 10 -f gif - | gifsicle --optimize=3 --delay=20 > change-font-name.gif
```
