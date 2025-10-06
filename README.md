# Audio Dataset Converter (Multi-format to WAV)

## Overview

This project was developed as part of my **undergraduate thesis work on audio-based research**.  
Since our dataset collection and preprocessing are done manually, we often receive audio files in multiple formats such as **MP3**, **FLAC**, **AAC**, and **MP4**.  
Converting each file manually is both **time-consuming** and **error-prone**.  

To solve this, I created a **fully automated, format-independent converter** that transforms all types of audio files into **WAV** format efficiently and reliably — with no manual intervention required.

---

## Features

- Automatically detects and converts all supported formats to `.wav`
- Supports: `.mp3`, `.aac`, `.mp4`, `.m4a`, `.flac`, `.ogg`, `.wav`
- Preserves the original folder and file structure
- Recursively scans all subfolders
- Skips files that are already in WAV format
- Provides a downloadable ZIP of the converted dataset
- Ideal for preparing large-scale audio datasets for ML/DL training

---



## Requirements

Run the following commands inside Google Colab before executing the main script:

```bash
!pip install pydub
!apt install ffmpeg -y
