```ad-info
IPTV: Internet Protocol Television
A wide concept to express video streaming and such
```

# Codec wars (exam question)
During 2004-6, internet started to work fast (no modem, no high download times), enough to stream **compressed video** - DEMOCRATIZATION OF THE INTERNET (ADSL 2+ reached *20+ Mbit/s*)

**Video over IP started to work**
	Pioneered by Realplayer, Quicktime, ...

## Moore's law
Now computing is bigger, so we can do harder processing encoding

## Netflix
Blockbuster but sent digitally through email. It started to use data-mining and big data collecting 
An emergency strategy was sharing all the content online, but it ended up in bankrupcy

## Youtube
People use their service to upload content and insert it into user's website (embed)
- Myspace users started to use this service in their coments and profiles

**Companies started using it after a Nike video with ronaldinho was released, leading to Google buying Youtube in 2006**

```ad-important
At the moment, up to 80% of data sent through the internet is a video
```

![[T4 - Future in codecs (updated 2026).pptx.pdf#page=19&rect=26,25,684,352|T4 - Future in codecs (updated 2026).pptx, p.19]]

So new challenges are **all focused** on IPTV: 
- Reduce data (decrease storage and delivery costs)
- Reduce bitrate (decrease information - fastest delivery)
- Reduce complexity (decrease latency) — key for live streaming and low-latency ABR (Adaptive Bitrate Streaming) …and ALL OF THAT WITHOUT LOSING ‘QUALITY’

```ad-info
This is still about compression, but focused towards IPTV streaming and ideally lossless and **no latency**.

With standard compression, we mainly wanted to reduce but rate and not lose much quality, **lossless factor and latency are now an important factor**
```

This leads to the codec wars, where codecs compete to be used in these streaming services for being the highest internet traffic.
Before, we had cases like JPEG and JPEG2000 were the latter was used more than the other due to patent or other issues, **it wasn't a competitition though, JPEG2000 just wasn't used**
- CODEC WARS DOES INVOLVE COMPETITION, WHERE CODECS HAVE THEIR OWN ADVANTAGES, DISADVANTAGES, BROWSER SUPPORT, AND THERE'S NO CLEAR "WINNER"

---
# Patents and codecs
If you get a patent, you get paid: every H.264-encoded video generates royalty income for MPEG LA licensors. At billions of devices worldwide, even tiny per-unit fees add up to significant revenue streams. HEVC patent wars generated estimated $100M+/year in disputes alone

*If you develop better codecs, you can offer better services and better user experiences for your customers. You can push or block other companies’ codecs in your hardware to avoid them to success (VHS vs BetaMax example).*
- That means creating competence by removing "cross play"
- Like android using usb c and apple using another
- Making each unique so they stand out as competence not by being better, but by using own technology

It’s the first time in history where internet companies fight with codecs to capture market share — not just video quality, but ecosystem lock-in.
- Twitch vs Youtube
- Video players
- ...

```ad-info
This extends beyond codecs
```

# VP8 (From VP family)
Google bought On2, and created this patent. It's a video file format.
Supported by:
- Opera
- firefox
- chrome
- chromium, which can play VP8 videos in HTML5 video tag* 

**Creative Commons Attribution 3.0**

```ad-abstract
According to Google VP8 is mainly used in connection with WebRTC and as a format for short looped animations, as a replacement for the Graphics Interchange Format (GIF)
```

- Very similar to .h264
- Changes the prediction modes (motion compensation)
- It uses DCT with 4x4 macroblocks and Hadamard transform

VP8 only supports progressive scan video signals with *4:2:0* chroma subsampling and 8 bits per sample · Macro blocks can comprise **4×4, 8×8, or 16×16 samples**
- Motion vectors have quarter-pixel precision

## Alt frames
A maximum of three frames can be referenced for temporal prediction: the last Golden Frame (may be an intra frame), alternate reference frame, and the directly preceding frame. The so-called alternate reference frames (altref) can serve as reference-only frames for displaying them can be deactivated.
- **Similar to $b$ frames**
# Matroska (.mkv)
It's a **container format**, which can container different encoders- It can hold an unlimited number of videos, text files, audio tracks, ...
- **But is entirely open in specification, with implementations consisting mostly of open source software**
- 

# h.265
ALso known as HEVC (High efficiency Video Coding)
Offers from 25% to 50% better data compression at the same level of video quality, or substantially improved video quality at the same bit rate. It supports resolutions up to 8192×4320, including 8K UHD

.h264 uses integer cosine transform (4x4 and 8x8 block sizes). HEVC uses integer DCT and DST transforms with varied block sizes between 4x4 and 32x32

```ad-info
It has a basic free version, but with mp4 a license has to be paid
```

- Does not support interlaced video
- HEVC replaces 16x16 microblocks (boring)

It uses a new revision of **CABAC** - 33 vector possibilities, and all of this leads to high compression rates

```ad-important
*In the context of codec wars, since it's not supported by firefox and chrome, it doesn't really stand out, but it's a clear indicator of competition as Google deliberately delayed HEVC adoption to push AV1*
```


# VP9 (VP8 successor)
As VP8, it's royalty free, but it now competes with h.265, kinda together to overcome VP1.
Unlike h.265, highly supported in many browsers paired with OPUS audio (**Server by Youtube**)

Not supported by Apple's and MAC safari, though supported by Android since version 4.4
- Parts of the format are covered by patents held by google
- THe company grants free usage of its own related patents based on reciprocity
- Still, Google is more interested in [[#AV1]]

```ad-info
Compared to VP8, it's main improvements in 64x64 coding units, good for the high resolution videos (UHD) h.265 can compress.
Also provides better motion estimation with more directions, and different RLE order (not serpentine)
```

# Webm
It uses [[#VP9]] encoder, it's primarily intended to offer a royalty-free alternative to use in the HTML5 video and the HTML5 audio elements.

It has a sister project WebP for images. **The development of the format is sponsored by Google**, and the corresponding software is distributed under a BSD license.

*The WebM container is based on a profile of Matroska. WebM initially supported VP8 video and Vorbis audio streams. In 2013, it was updated to accommodate VP9 video and Opus audio.*
- Again, Google rules and creates conflict with safari, which is still used by a wide range of people

```ad-caution
In the video comparing VP9 and VP8, the comparison is useless since the video was uploaded to youtube with a single codec
```

# AV1 (Successor to VP9)
```ad-info
**Specifications**
- Use 64x64 and 128x128 **SUPERBLOCKS**
- More advanced Huffman coding (Daala entropy coding)
- **Adds perceptual analysis to video (as in psychoacoustics)**
- Intra prediction done with paeth predictor
```

First codec to be adopted by *Apple*

Storage and traffic costs: Apple Photos stores billions of images and videos on iCloud. At AV1’s compression efficiency, that’s hundreds of petabytes of storage savings annually — real money at cloud storage scale.

In the context of codec wars:
AV1 was announced with the creation of the Alliance for Open Media on 1 September 2015. The Alliance's goal is to combine its members' technology and expertise to develop a video format that is royalty-free, has higher compression efficiency and is more suitable for use in browsers and on the web

**Google, Mozilla and Cisco** are the ones uniting their research, but largest patent belongs to GOOGLE. If any of the other companies, which are granted royalty free license to AV1 products sues google or any other, they lose their license
- THEY'RE BENEFITING FROM STAYING IN GOOGLE, thus developing their own codec might lead to legal issues
## Switch frame (S-frames)
A new interframe type that can be predicted using an already decoded reference frames from a higher resolution version of the same video to allow

```ad-info
This approach to encoding starts to take into account video streaming, which has become more and more popular through time
```

```ad-hint
Youtube, netflix, facebook and switch use AV1
```

# Quality of encoding 
## Quality metrics
- PSNR
- VMAF (Video multimethod assesment fusion): **MOST IMPORTANT**
	*Created by netfix, perceptual quality metric, trained on human viewing studies.
	Combines VIF (detail fidelity), ADM (motion artifacts), and motion estimation. Strongly correlated with Mean Opinion Scores.*

- SSIM (Structural Similarity Index)

In terms of importance, VMAF, PSNR, SSIM


# Future Codecs
## EVC (Essential Video Coding)
- Designed specifically to avoid patent traps

### VVC (Versatile video coding)
- 50% bit rate reduction
- 10-20x times more complex than others

### LCEVC
- a fundamentally different approach — not a replacement codec but an enhancement layer that adds resolution/quality on top of ANY existing codec (H.264, H.265, AV1). The base codec does the heavy lifting at low resolution; 

These previous 3 are "fighting" in the codec wars, they're not better or worse, which makes it hard for them to compete

# Content aware encoding
![[T4 - Future in codecs (updated 2026).pptx.pdf#page=120&rect=30,79,663,288|T4 - Future in codecs (updated 2026).pptx, p.120]]
- The bigger, the more encoding settings needed, but the more we can compress, encode (less bitrate)
## Per title encoding
![[T4 - Future in codecs (updated 2026).pptx.pdf#page=117&rect=102,23,574,353|T4 - Future in codecs (updated 2026).pptx, p.117]]

## Per chunk encoding
Video cut into fixed length chucks (N-seconds), where each gets its own encoding settings

## Per-short encoding
Detects shots with camera cuts and applies encoding to them


![[T4 - Future in codecs (updated 2026).pptx.pdf#page=123&rect=35,68,686,307|T4 - Future in codecs (updated 2026).pptx, p.123]]
![[T4 - Future in codecs (updated 2026).pptx.pdf#page=124&rect=28,93,680,307|T4 - Future in codecs (updated 2026).pptx, p.124]]

# AI Encoding
It can act on many stages of the encoding pipeline
1. Per scene bitrate **prediction**
2. Perpectually driven optimization
3. Super resolution at decode
4. GPU Accelerated decoding
5. GPU Accelerated encoding
6. Frame interplolation
7. Deepfakes


Up to know, video codecs have been evolved to adapt to streaming technologies, IPTV. With this achieved, they will probably shift the focus to new devices such as VR
