# 🎬 NotebookLM Covers - Small Video Wrapper for Podcasts

A web-based tool that generates optimized FFmpeg commands to create compact video wrappers for your podcast episodes. Instead of embedding cover images as metadata (which often fails), this tool creates a video file where your cover art becomes the visual component.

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

This tool creates a **minimal video wrapper** around your audio file:
- Your cover image becomes the video's visual content (1 frame per second)
- Audio remains in original quality (or optimized for MP4 compatibility)
- Resulting file is only ~10-20% larger than original audio
- **Universal compatibility** - works everywhere videos are supported
- Cover art displays as thumbnail across all platforms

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

3. **Generate command**
   - Click "Generate Optimized FFmpeg Command"
   - Copy the generated command

4. **Run the command**
   - Open terminal/command prompt
   - Navigate to the folder containing your audio and image files
   - Paste and run the generated FFmpeg command

5. **Share your video**
   - The output file (`[original_name]_podcast.mp4`) is ready to share
   - Cover image will appear as thumbnail everywhere

### Method 2: Manual FFmpeg Command

If you prefer to run FFmpeg directly, use this template:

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

## 🔧 Technical Details

### Optimization Features

- **1 FPS framerate**: Minimal video frames for static image
- **CRF 28**: Optimal compression for static images (no visible quality loss)
- **720x720 resolution**: Perfect for mobile and social media thumbnails
- **Smart audio handling**:
  - MP3 files: Re-encoded to AAC (128k bitrate) for MP4 compatibility
  - M4A/AAC files: Stream copied (no quality loss)
- **veryslow preset**: Maximum compression efficiency
- **Cross-platform compatibility**: Works on Windows, macOS, and Linux

### File Size Comparison

| Original | Traditional Video | This Tool | Savings |
|----------|-------------------|-----------|---------|
| 50MB MP3 | ~500MB (30fps) | ~55MB | **90% smaller** |
| 100MB AAC | ~1GB (HD video) | ~105MB | **90% smaller** |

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
- For even smaller files, try increasing CRF value (30-35)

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
