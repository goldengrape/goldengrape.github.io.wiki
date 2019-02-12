* 将本目录下所有mp4视频文件加速1.6倍, 存入/speedup目录中.

```
for i in *.mp4; 
do ffmpeg -i "$i" -b:v 2000k -filter_complex "[0:v]setpts=0.625*PTS[v];[0:a]atempo=1.6[a]" -map "[v]" -map "[a]" "./speedup/$i"; 
done
```