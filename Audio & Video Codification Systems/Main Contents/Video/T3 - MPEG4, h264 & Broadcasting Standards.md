# HDTV
720p and 1080p, which is 4x the resolution of Standard Definition
- Uncompressed needed at least $1Gbit/s$
- Even with compression, MPEG-2 could not handle such high bit rates

```ad-info
720p: 1280x720, HD ready or standard HD
1080p: 1920x1080, Full HD

Both are progressive and 16:9, and were inspired by *Apple Quicktime*
```
# MPEG-4 (1998)
*A graphics is a video compression algorithm standard based on MPEG 1 and MPEG 2*
- Wavelet based MPEG-4 files can be smaller than JPEG or Quicktime files

It introduced the concept of **Video Object (VO) and Video Object Plane (VOP)**
## Shape coding
![[T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx.pdf#page=19&rect=17,31,719,314|T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx, p.19]]
First codec that tries to code shape (or texture, or motion) information into the bitstream

## Sprite coding
 A sprite is an especially composed VO that is visible throughout an entire piece of video sequence. For example, the sprite generated from a panning sequence contains all the visible pixels of the background throughout the video sequence. Portion of the background may not be seen in certain frames due to the occlusion

Additionally, MPEG-4 could also perform **interlaced coding and wavelet based texture coding**
## Spatial and temporal scalability
![[T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx.pdf#page=24&rect=25,85,655,236|T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx, p.24]]
Temporal scalability:
![[T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx.pdf#page=25&rect=4,94,711,282|T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx, p.25]]

# MP4
**mp4** introduces the container concept, **IT HOLDS STREAMS ENCODED IN DIFFERENT WAYS**
- There can be multiple streams or tracks
- Each encoded in many ways 

```ad-caution
CONTAINER $\neq$ ENCODER 
```

A video container holds a codec, and the codec then applies to video, audio and subtitles:
![[T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx.pdf#page=30&rect=121,21,609,357|T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx, p.30]]
The main advantage this brings is that, for each *audio stream*, we can have different encoding techniques (AAC, MP3, OGG, ...)
- **Containers contain a mix of codecs for diferent streams**

Audio Streams are usually paired to audio for consistency, but it's not enforced. The same between video and audio

```ad-example
1 MPEG video track, 2 MP3 audio tracks, 1 AAC audio track, 1 close caption/subtitles track
```

---

**MPEG4 also allows us to use DRM**
# DRM (Digital Rights Management)
These are tools that provide technological protection measures (TPM) as a set of access control technologies for restricting the use of propietary hardware and copyrighted works.

*DRM technologies control the modification and distribution of copyrighted works*
- Hardware and software - Based on encryption

MPEG-4 family codecs also include a far more efficient video codec, with that being $h.264 / AVC$ (Advanced Video Coding) / MPEG-4 Part 10 
-  A joint project of ITU-T Video Coding Experts Group and ISO/IEC MPEG, finalized in 2003

---

# h.264 (2003)
Also known as **AVC** (Advanced Video Coding) or MPEG-4 part 10, Advanced Video Coding (MPEG-4 AVC) is a compression standard based on *block oriented, motion compensated integer DCT coding*
- Most commonly used format (91% of vidoe industry devs)
- Up to 8K UHD

```ad-info
As MPEG-2 was born for a broadcasting upgrade (interlaced content, satellite, cable

H.264 was born for a world of both broadcast HD and internet streaming: same content, radically different delivery channels, one codec efficient enough to serve them all.

MPEG 4 tried to achieve:
- Increase compression efficiency (at least 50% more than MPEG 2)
- Enabling object-based video (separate objects with independent properties),
```
![[T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx.pdf#page=49&rect=121,22,611,278|T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx, p.49]]
## Advantages
1. Motion compensation (**using variable block sizes compared to standard MPEG 2 (16x16 macroblocks)**)
	1. Flat areas use large blocks
	2. LESS RESIDUAL TO ENCODE (better results, less differences to take into account)
2. Replaces RLE + entropy coding with **CAVLC** and **CABAC**
	1. CABAC is 10-15% more efficient than CAVLC but CPU intensive when decoding


## Context-adaptive variable-length coding (CAVLC)
```ad-important
Still uses serpentine RLE
```
As entropy coding, it's **lossless**, used to encode residual, zig-zag order, blocks of transform coefficients by exploiting 4x4 quantized block properties 

The RLE and coding is as follows:
- Get the non-zero numbers and put them in a list, these are the **coefficients**
- Start from the last 1 and count the amount of 1s that follow counting down (max of 3)
- MIx both number into a **coefficient token, to be encoded**

From the trailing ones, from left to right, set to 1 if negative and 0 if positive
For the remaining coefficients, reverse order

For the total zeros, count the number of total zeros before the last one

Lastly, run_before encoding. **Get zeros between non-zero coefficients** and use run_before VLC tables
## Context-adaptive binary arithmetic coding (CABAC)
As entropy coding, it's lossless, but it provides much better compression than others at the cost of not being fully compatible with all H.264 Profiles (Baseline and extended profiles)
- More CPU usage, but more effective than CAVLC
![[T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx.pdf#page=63&rect=108,18,618,357|T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx, p.63]]
Serpentine order is still used, though encoding method differs significantly
## H.264 Currently
- Still used a lot, even when there are better alteratives (business prefers h264 for economical reasons)

# H.265 / HEVC
Another format that offers an extra 50% in compression but patent licensing slowed down adoption. Just like JPEG 2000, even if better, it isn't really used in the current world due to patents and overall economic reasons

---
# Broadcasing Standards
```ad-info
MPEG-TS also exists, it's just an MP4 container adapted to video stream
```
![[T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx.pdf#page=73&rect=29,18,708,340|T3 - MPEG4, H264 and Broadcasting Standards (updated 2026).pptx, p.73]]

The signals can be sent by **air, by satellite, or cable**

## Digital Video Broadcasting (DVB)
	Europe, Africa, Australia, ...

DVB-**T** -> **T**errestrial 
DVB-T2 -> Terrestrial upgraded (2nd gen: higher capacity, H.265/UHD capable)
DVB-**C** -> **C**able 
DVB-**S** -> **S**atellite

```ad-info
This same notation applies to all broadcasting standards
```

DVB-T2 can support MPEG-2, h.264 / AVC , h.265 / HEVC for video and **AAC, Dolby Digital (AC-3) and MP3** (Mpeg-1)


DVB-T Can support:
- MPEG-2 for SD
- H.264 for HD
- H.265 / HEVC for UHD/4K (*If DVB - T2*)

- AAC, AC-3 (Dolby Digital), MP3 for Audio
### DVB $\to$ IPTV
We want to transmit through the internet, no antennas needed
- TV manufractrurers should already establish IP connection with services
- Clients shouldn't go directly to broadcaster's website's for IP

## Integrated Services Digital Broadcasting (ISDB)
	South America, Japan

Can support:
- MPEG 2 for SD Channels
- h.264 for HD Channels

```ad-caution
ISDB-Tb only use -h264, no MPEG 2 (no dedicated codec for SD)
```

- AAC for Audio (royalty issues)

## Advanced Television Systems Commitee (ATSC)
	America

A replacement for the analog NTSC standard, now primarily 1080i and 720p. It can carry multiple information channels on a single stream

Can support:
- MPEG-2 for SD channels
- .h264 for HD channels

- AC-3 audio

## Digital Multimedia Broadcast - Terrestrial/Handheld (DTMB)
Created their own system to avoid paying royalties, **even using they're own codec family (AVS)**

Can support:
- AVS, AVS + (Audio Video coding Standard): *Comparable to h.265*
- AV3 competes with h.266, debatably more powerful, but avoids FFMPEG / ITU ROYALTIES
- MPEG2, h.264

- DRA (Dynamic resolution Adaptation): Competes with AAC and AC-3 (*Royalty free for chinese manufracturers*)
- AAC, AC-3, MP2, MP3