# 🎬 NotebookLM Covers - Small Video Wrapper for Podcasts

A web-based tool that generates optimized FFmpeg commands to create compact video wrappers for your podcast episodes with **dual compression modes**. Choose between Standard mode for balanced quality/size or Hard Compress mode for maximum space savings. Instead of embedding cover images as metadata (which often fails), this tool creates a video file where your cover art becomes the visual component.

## 🚀 Quick Mode Comparison

| Feature | Standard Mode | Hard Compress Mode |
|---------|---------------|-------------------|
| **File Size** | ~10-20% larger than audio | ~30-40% smaller than Standard |
| **Video Quality** | CRF 28, 720x720, 1fps | CRF 40, 480x480, 0.5fps |
| **Audio Quality** | 128k AAC or original | 64k AAC, 22kHz |
| **Best For** | Social media, YouTube, general use | Email, limited bandwidth, storage |
| **Encoding Speed** | Slower (veryslow preset) | Faster (ultrafast preset) |

## 🎯 Motivation

Adding images as metadata to audio files doesn't always work reliably across different platforms and applications. This is especially problematic when sharing content through:

### WhatsApp
- Audio metadata (including cover images) is often stripped when sending audio files
- Recipients see a generic audio icon instead of your podcast cover
- No visual representation of your content

### Other Platforms with Similar Issues

#### **Social Media Platforms**
- **Instagram/TikTok**: Audio metadata is frequently lost during upload processing
- **Twitter/X**: Embedded covers may not display consistently across different devices
- **Facebook**: Audio sharing strips most metadata, showing only generic audio thumbnails

#### **File Sharing Services**
- **Google Drive/Dropbox**: Metadata preservation varies by file type and sharing method
- **Email attachments**: Many email clients strip or ignore audio metadata
- **Cloud storage**: Some services compress or re-encode files, losing metadata

#### **Music/Podcast Apps**
- **Apple Podcasts**: May not always display embedded artwork correctly
- **Spotify for Podcasters**: Sometimes requires manual artwork upload separate from audio
- **Pocket Casts/Castbox**: Metadata handling varies across platforms

#### **Cross-Platform Sharing**
- **AirDrop (iOS/macOS)**: Works well but limited to Apple ecosystem
- **Bluetooth sharing**: Often strips all metadata
- **File transfer apps**: Varies widely in metadata preservation

## 🚀 Solution

This tool creates a **minimal video wrapper** around your audio file with two compression modes:

#### Standard Mode (Recommended)
- Your cover image becomes the video's visual content (1 frame per second)
- Audio remains in original quality (or optimized for MP4 compatibility)
- Resulting file is only ~10-20% larger than original audio
- Best quality for social media and general sharing

#### Hard Compress Mode (Ultra-Small)
- Aggressive compression for maximum space savings
- 30-40% smaller files than Standard mode
- Perfect for email attachments and limited bandwidth
- Some quality trade-offs for dramatically smaller file sizes

#### Universal Compatibility
- Works everywhere videos are supported
- Cover art displays as thumbnail across all platforms
- MP4 format ensures maximum compatibility

## 📋 Prerequisites

### FFmpeg Installation

#### macOS
```bash
brew install ffmpeg
```

#### Windows (Chocolatey)
```bash
choco install ffmpeg
```

#### Windows (WinGet)
```bash
winget install ffmpeg
```

#### Ubuntu/Debian
```bash
sudo apt update && sudo apt install ffmpeg
```

#### Fedora/CentOS
```bash
sudo dnf install ffmpeg
```

#### Other Linux Distributions
Use your package manager or download from [ffmpeg.org](https://ffmpeg.org/download.html)

## 🎮 Usage

### Method 1: Web Interface (Recommended)

1. **Open the web application**
   - Open `index.html` in your browser
   - Or serve it with a local web server

2. **Select your files**
   - Choose your audio file (MP3, M4A, AAC, etc.)
   - Select your cover image (JPG, PNG, etc.)
   - Square images (1:1 aspect ratio) work best

3. **Choose compression level**
   - **Standard Mode**: Click "Generate Optimized FFmpeg Command" (recommended for most users)
     - Balanced quality and file size
     - Best visual quality for social media
     - Audio quality preserved or optimized to 128k AAC
     - Perfect for YouTube, Instagram, Twitter, and general sharing
   - **Hard Compress Mode**: Click "⚡ Hard Compress (Smallest Size)" (when file size is critical)
     - 30-40% smaller files than Standard mode
     - Lower visual quality but still recognizable
     - Audio reduced to 64k AAC at 22kHz (telephone quality)
     - Ideal for email attachments, limited bandwidth, or storage constraints

4. **Generate command**
   - Copy the generated command

5. **Run the command**
   - Open terminal/command prompt
   - Navigate to the folder containing your audio and image files
   - Paste and run the generated FFmpeg command

6. **Share your video**
   - The output file (`[original_name]_podcast.mp4` or `[original_name]_podcast_ultra.mp4`) is ready to share
   - Cover image will appear as thumbnail everywhere

### Method 2: Manual FFmpeg Command

If you prefer to run FFmpeg directly, use these templates:

#### Standard Mode (Balanced Quality/Size)
```bash
ffmpeg -y \
  -loop 1 -framerate 1 -i "your_cover.jpg" \
  -i "your_audio.mp3" \
  -c:v libx264 -preset veryslow -tune stillimage -crf 28 \
  -c:a aac -b:a 128k \
  -shortest \
  -vf "scale=720:720:force_original_aspect_ratio=decrease,pad=720:720:(ow-iw)/2:(oh-ih)/2,format=yuv420p" \
  -movflags +faststart \
  "output_podcast.mp4"
```

#### Hard Compress Mode (Maximum Compression)
```bash
ffmpeg -y \
  -loop 1 -framerate 0.5 -i "your_cover.jpg" \
  -i "your_audio.mp3" \
  -c:v libx264 -preset ultrafast -tune stillimage -crf 40 -keyint_min 300 \
  -c:a aac -b:a 64k -ar 22050 \
  -shortest \
  -vf "scale=480:480:force_original_aspect_ratio=decrease,pad=480:480:(ow-iw)/2:(oh-ih)/2,format=yuv420p" \
  -movflags +faststart \
  -avoid_negative_ts make_zero \
  "output_podcast_ultra.mp4"
```

## 🔧 Technical Details

### Optimization Features

#### Standard Mode (Balanced Quality/Size)
- **1 FPS framerate**: Minimal video frames for static image
- **CRF 28**: Optimal compression for static images (no visible quality loss)
- **720x720 resolution**: Perfect for mobile and social media thumbnails
- **Smart audio handling**:
  - MP3 files: Re-encoded to AAC (128k bitrate) for MP4 compatibility
  - M4A/AAC files: Stream copied (no quality loss)
- **veryslow preset**: Maximum compression efficiency
- **Cross-platform compatibility**: Works on Windows, macOS, and Linux

#### Hard Compress Mode (Maximum Compression)
- **0.5 FPS framerate**: Half the frame rate for smaller files
- **CRF 40**: Aggressive compression (some quality loss)
- **480x480 resolution**: Smaller than mobile for maximum space savings
- **Ultra-low audio quality**:
  - Always re-encoded to AAC (64k bitrate)
  - Reduced to 22kHz sample rate
- **ultrafast preset**: Quick encoding with smaller file sizes
- **Trade-off**: Lower quality for significantly smaller files

### File Size Comparison

| Original | Traditional Video | Standard Mode | Hard Compress | Savings |
|----------|-------------------|---------------|---------------|---------|
| 50MB MP3 | ~500MB (30fps) | ~55MB | ~35MB | **93% smaller** |
| 100MB AAC | ~1GB (HD video) | ~105MB | ~70MB | **93% smaller** |

**Note**: Hard Compress mode achieves 30-40% smaller files than Standard mode, with some quality trade-offs.

## ⚡ Hard Compress Feature

### When to Use Hard Compress Mode

Perfect for situations where file size is more important than maximum quality:

#### 📧 Email Sharing
- **Gmail/Outlook limits**: Stay under attachment size limits
- **Corporate email**: Bypass restrictive file size policies
- **Bulk sharing**: Send multiple podcast episodes efficiently

#### 📱 Limited Bandwidth
- **Slow connections**: Faster uploads/downloads
- **Mobile data**: Save bandwidth costs
- **Rural areas**: Work with poor internet connectivity

#### 💾 Storage Constraints
- **Cloud storage**: Maximize free tier usage
- **External drives**: Fit more files in limited space
- **Backup systems**: Reduce storage costs

#### 🚀 Quick Sharing
- **WhatsApp**: Bypass file size restrictions
- **SMS/MMS**: Send podcasts via messaging apps
- **Instant messaging**: Share without compression delays

### Hard Compress Trade-offs

**Visual Quality**:
- CRF 40 vs Standard's CRF 28 (more compression artifacts)
- 480x480 vs 720x720 resolution
- 0.5 fps vs 1 fps (potentially less smooth)

**Audio Quality**:
- 64k AAC vs 128k AAC or original quality
- 22kHz sample rate (telephone quality)
- Always re-encoded (no stream copying)

**Compatibility**:
- Same universal MP4 compatibility
- Works everywhere Standard mode works
- Thumbnails still display correctly

## 🎨 Supported Formats

### Audio Input
- MP3, M4A, AAC, WAV, FLAC, OGG, and more
- Any format supported by your FFmpeg installation

### Image Input
- JPG, PNG, GIF, BMP, TIFF, WebP
- Any format supported by your FFmpeg installation
- **Recommendation**: Square aspect ratio (1:1) for best results

### Output
- MP4 (H.264 video + AAC audio)
- Universally compatible across all platforms and devices

## 🌟 Use Cases

### Podcast Distribution
- **Apple Podcasts**: Upload video version with visible cover art
- **Spotify**: Enhanced visual presentation
- **YouTube**: Video podcast with static cover display

### Social Media Sharing
- **WhatsApp**: Recipients see your cover art immediately
- **Instagram Stories**: Eye-catching podcast previews
- **Twitter/X**: Professional appearance with visible branding

### Professional Distribution
- **Email newsletters**: Visual podcast episodes
- **Website embedding**: Video players show your cover art
- **File sharing**: Professional presentation in shared folders

## 🔍 Troubleshooting

### "ffmpeg command not found"
- Ensure FFmpeg is properly installed
- Add FFmpeg to your system PATH
- Try running `ffmpeg -version` to verify installation

### Large output file
- This is normal - video containers add minimal overhead
- The file will still be much smaller than a traditional video
- For even smaller files, use the "Hard Compress" mode
- Hard Compress mode can reduce file size by 30-40% compared to Standard mode

### Hard Compress quality concerns
- Hard Compress uses CRF 40 (vs Standard's CRF 28) for maximum compression
- Audio is reduced to 64k AAC at 22kHz (telephone-quality)
- Video resolution is 480x480 (vs Standard's 720x720)
- Use Hard Compress only when file size is critical
- Standard mode provides much better quality for minimal size increase

### Image quality issues
- Use higher resolution source images
- Avoid heavily compressed images
- Square images work best (Instagram/Twitter optimized)

### Audio sync issues
- Ensure audio file is not corrupted
- Check that FFmpeg can read your audio format
- Try converting audio to MP3 first if issues persist

## 🤝 Contributing

This is a simple web-based tool. To contribute:

1. Fork the repository
2. Make your improvements to `index.html`
3. Test the FFmpeg command generation
4. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- FFmpeg team for the amazing multimedia framework
- shadcn/ui for the beautiful design inspiration
- The podcast community for the inspiration to solve this problem

---

**Made with ❤️ for podcasters who deserve to have their cover art seen everywhere!**
