<!-- SPDX-License-Identifier: MPL-2.0 -->

# test-media

The larger media files ngfxe's real-time suite puts on a phone (`tools/measure/ngfxe-bench/js/rt-rows.mjs`), each
the smallest that still gives its scene its heaviest load. They are the project's own, made from synthetic sources with
ffmpeg 8.1.1 (its `-fflags +bitexact -flags +bitexact` output, which the commands below make again byte for byte), and
under the Mozilla Public License 2.0 as the project's other files here. The small ones are in ngfxe's `tests/media`.

| File | Bytes | SHA-256 | What it is |
|---|---|---|---|
| `rt-2048x1536.jpg` | 205,101 | `e05086013e3cbf520842aa8c568bbee950720f6e47b8e34f839448b2d266608d` | a 3-megapixel JPEG, baseline 4:2:0, a fractal with grain |
| `rt-3264x2448.jpg` | 444,646 | `32656718b66535ff19a099916904ba8d02d78c4f650980a8206679e8862fd653` | an 8-megapixel JPEG, the same picture: the largest the Nokia 6230 (05.50) was seen to open |
| `rt-tone.mp3` | 128,731 | `8c3035135f6d8d7b06e521354457407e199da67239a952b0a79379ebf9e7cc87` | 8 s of two chords with a whistle and a little noise, MPEG-1 Layer III at 44.1 kHz, stereo, 128 kbit/s, no Info frame |
| `rt-tone.aac` | 98,761 | `3b3042859c6587a776e7b127fc806148c84b58b572561c25ebf3995dd3abfb27` | the same 8 s, AAC-LC in ADTS at 44.1 kHz, stereo, 96 kbit/s |
| `rt-h263-qcif30.3gp` | 815,104 | `cb7f5edb53f5ee809f483e413e07cb794534dc84ea88f9ebe339dafa474ae859` | 8 s of a moving test card with grain, H.263 QCIF (176x144) at 30 frames a second and 768 kbit/s, a chord in AMR-NB 12.2 kbit/s, in 3GP |
| `rt-mp4v-qcif30.3gp` | 815,058 | `826b7358efa7a13aed579c47db103a8a25f558ce9907ccfa43e3dc43eb723df0` | the same in MPEG-4 Visual |

## How they were made

```sh
BX="-fflags +bitexact -flags +bitexact"
# the pictures: the Mandelbrot set with uniform grain, quality 8
for s in 2048x1536 3264x2448; do
  ffmpeg -f lavfi -i "mandelbrot=size=$s:start_scale=2:end_scale=2" -frames:v 1 \
    -vf "noise=alls=12:allf=u,format=yuvj420p" -q:v 8 $BX rt-$s.jpg
done
# the sound: two chords, a whistle and a little noise, a different chord on each side
CH="aevalsrc=exprs='0.25*sin(2*PI*220*t)+0.2*sin(2*PI*277.2*t)+0.2*sin(2*PI*329.6*t)+0.1*sin(2*PI*1760*t)*sin(2*PI*3*t)+0.05*(random(0)*2-1)|0.25*sin(2*PI*246.9*t)+0.2*sin(2*PI*311.1*t)+0.2*sin(2*PI*370*t)+0.1*sin(2*PI*2093*t)*sin(2*PI*2*t)+0.05*(random(1)*2-1)':s=44100:d=8"
ffmpeg -f lavfi -i "$CH" -c:a libmp3lame -b:a 128k -write_xing 0 -id3v2_version 0 $BX rt-tone.mp3
ffmpeg -f lavfi -i "$CH" -c:a aac -b:a 96k -f adts $BX rt-tone.aac
# the clips: the test card with grain at 30 frames a second, a chord at 8 kHz
V="testsrc2=size=176x144:rate=30:duration=8,noise=alls=24:allf=t+u"
A="aevalsrc=exprs='0.3*sin(2*PI*220*t)+0.25*sin(2*PI*330*t)+0.2*sin(2*PI*440*t)*sin(2*PI*1*t)':s=8000:d=8"
for c in h263 mpeg4; do
  ffmpeg -f lavfi -i "$V" -f lavfi -i "$A" -c:v $c -b:v 768k -maxrate 768k -bufsize 768k -g 30 \
    -c:a libopencore_amrnb -b:a 12.2k -ac 1 $BX rt-$([ $c = h263 ] && echo h263 || echo mp4v)-qcif30.3gp
done
```

## What the phone does with them

Measured on the Nokia 6230's 05.50 in ngfxe (the real-time suite's probe): JPEGs from 640x480 to 3264x2448 open
fitted to the screen and zoom; an MP3 and an AAC in ADTS play and can be its ringing tone (an MP3 whose first frame is an
Info frame is refused: `-write_xing 0` leaves none); 3GP clips of H.263 or MPEG-4 Visual up to QCIF play with their AMR
sound (an AAC track plays silent; CIF, QVGA and H.264 are refused). At 30 frames a second the phone's player advances
its clip about 0.9 s a second at every bitrate tried, where a 15 frames a second clip keeps time: the phone's own
limit, not the emulator's.
