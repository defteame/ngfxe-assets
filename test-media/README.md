<!-- SPDX-License-Identifier: MPL-2.0 -->

# test-media

The larger media files ngfxe's real-time suite puts on a phone (`tools/measure/ngfxe-bench/js/rt-rows.mjs`), each
the smallest that still gives its scene its heaviest load. They are the project's own, made from synthetic sources with
ffmpeg 8.1.1 (its `-fflags +bitexact -flags +bitexact` output, which the commands below make again byte for byte), and
under the Mozilla Public License 2.0 as the project's other files here. The small ones are in ngfxe's `tests/media`.

Each file is an entry of [`test-media.yaml`](test-media.yaml): its size and SHA-256, its licence, and the line below
whose command makes it again. ngfxe's guard passes a file here only as its entry records it.

| File | What it is |
|---|---|
| `rt-2048x1536.jpg` | a 3-megapixel JPEG, baseline 4:2:0, a fractal with grain |
| `rt-3264x2448.jpg` | an 8-megapixel JPEG, the same picture: the largest the Nokia 6230 (05.50) was seen to open |
| `rt-tone.mp3` | 8 s of two chords with a whistle and a little noise, MPEG-1 Layer III at 44.1 kHz, stereo, 128 kbit/s, no Info frame |
| `rt-tone.aac` | the same 8 s, AAC-LC in ADTS at 44.1 kHz, stereo, 96 kbit/s |
| `rt-h263-qcif30.3gp` | 8 s of a moving test card with grain, H.263 QCIF (176x144) at 30 frames a second and 768 kbit/s, a chord in AMR-NB 12.2 kbit/s, in 3GP |
| `rt-mp4v-qcif30.3gp` | the same in MPEG-4 Visual |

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
