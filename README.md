# ComfyUI-3-step-Music-Generator-AceStep-YuE2-
## a 3 step workflow using AceStep and then YuE2 Cover twice to generate a song with high variance, and high quality
## Recommended to have at least 16GB VRAM for this workflow

I have done much experimenting with both Ace,Step and Yue2 models, and found that each had a quality the other lacked. To fix this, i created this workflow.

AceStep provides the initial melody and base track, as it seems to have a more dynamic range when generating

As AceStep tends to have a much more compressed sound, the song then goes through 2 YuE2 passes to increase the quality of the final output

The only consequence is that this takes this takes (at least on a 4060Ti 16GB) about 2 minutes for every minute of audio in the final output

## All of the below notes are also included in a text-node in the workflow
## There is also a simplified guide in purple for those unsure of what to tweak when starting out


# Three-Step Music Generator
## AceStep v1.5 XL SFT BF16 -> YuE2 Cover -> YuE2 Cover



# Green Nodes - Prompts

## - **AceStep Lyrics**
 - descriptors can be used in section titles, eg. "[Chorus - harsh vocals, distorted guitar, fast drums]" in this first Ace Step

## - **YuE2 Lyrics (both steps)**
 - Use the same lyrics, but without descriptors in the section titles, eg. "[Chorus]".

## - **Style**
 - same will be used for all steps.

## - **SongTitle** - adds a title to the end of the filename

# Blue Nodes - Melody & Pace

## - **TextEncode**
**Main settings to change**
 - **bpm** - song pacing/speed
 - **timesignature** - beats per bar
 - **language** - this should match the language of the lyrics
 - **keyscale** - the musical key the song will be in

**Typically leave alone**
 - **generate_audio_codes** - default value is true
 - **cfg_scale** - default value is **5.0**
 - **temperature** - default value is **0.9**
 - **top_p** - default value is **1**
 - **top_k** - default value is **0**
 - **min_p** - default value is **0**

## - **Song Duration**
 - **value** - song length in seconds - recommended max is approx 330 seconds (5½ minutes) for 16GB VRAM

This will be the main influence on song length, you can leave the YuE2 models set to 600 seconds max to avoid cutting the song off

It will work when at higher values, but generation time increases massively due to offloading to regular RAM

## - **Seed**
 - Typically this will be randomise for easy multi-generation, or fixed when testing variations

## - **Save Audio**
 - **Filename** - Recommended to keep the minimum here to %Seed.Value% %SongTitle.value%

# Red Nodes - Models & Sampler/Scheduler

## **Settings to consider tweaking if you are experienced**
 - **cfg** - default is **5**
 - **sampler** - default is **er_sde**
 - **scheduler** - default is **linear_quadratic**

Euler+Simple can also be used, but I have found this to be more likely to sing the section descriptors

# Yellow Nodes - Intermediary Audio Outputs
 - Typically bypassed. These can be enabled if you want to generate an audio file to check the quality of each pass as it generates, or to get a preview before the final result - keep in mind these are typically lower quality than the final output





Typically bypassed. These can be enabled if you want to generate an audio file to check the quality of each pass as it generates, or to get a preview before the final result - keep in mind these are typically lower quality than the final output
