# Audio & Video Merger App

A browser-based application that combines separate audio and video files into a single video file using FFmpeg.wasm.

## Features

- **Separate File Inputs**: Select video and audio files independently
- **Real-time Progress**: Visual progress bar showing merge progress
- **Browser-based Processing**: All processing happens in the browser using WebAssembly
- **Download Support**: Download the merged video file
- **Preview**: Preview the merged video directly in the browser
- **Error Handling**: Comprehensive error messages and user feedback

## How to Use

1. **Select Video File**: Click on the video file input and choose a video file (MP4, WebM, etc.)
2. **Select Audio File**: Click on the audio file input and choose an audio file (MP3, WAV, AAC, etc.)
3. **Merge**: Click the "Merge Audio & Video" button to start the merging process
4. **Wait**: The app will process the files (progress is shown in real-time)
5. **Preview**: Once complete, the merged video will be displayed
6. **Download**: Click the "Download Merged Video" button to save the file

## Technical Details

### FFmpeg Command Used

```bash
ffmpeg -i input_video.[ext] -i input_audio.[ext] -c:v copy -c:a aac -strict experimental -shortest output.mp4
```

**Command breakdown:**
- `-i input_video.[ext]`: Input video file
- `-i input_audio.[ext]`: Input audio file
- `-c:v copy`: Copy video stream without re-encoding (faster)
- `-c:a aac`: Encode audio to AAC format
- `-strict experimental`: Allow experimental codecs
- `-shortest`: Finish encoding when the shortest input stream ends
- `output.mp4`: Output file in MP4 format

### How It Works

1. **File Loading**: User selects video and audio files via file inputs
2. **FFmpeg Initialization**: FFmpeg.wasm loads when the merge button is clicked
3. **File Writing**: Both files are written to FFmpeg's virtual filesystem
4. **Processing**: FFmpeg merges the audio and video streams
5. **Output**: The merged video is read from the virtual filesystem
6. **Display & Download**: The video is displayed in a video element and made available for download

## Browser Compatibility

This app requires a modern browser with:
- WebAssembly support
- SharedArrayBuffer support (for multi-threaded version)
- File API support

Tested browsers:
- Chrome/Edge 85+
- Firefox 79+
- Safari 15.2+

## File Size Considerations

- Large files may take longer to process
- Processing is done entirely in the browser's memory
- For very large files (>500MB), ensure your device has sufficient RAM

## Supported Formats

### Video Formats
- MP4
- WebM
- AVI
- MOV
- MKV

### Audio Formats
- MP3
- WAV
- AAC
- M4A
- OGG

## Troubleshooting

**Merge button is disabled:**
- Make sure both video and audio files are selected

**Processing fails:**
- Check browser console for detailed error messages
- Ensure files are not corrupted
- Try smaller files first to verify the app works

**Video doesn't play after merge:**
- Some browsers may not support the merged format
- Try downloading and playing in a media player like VLC

## Performance

- Video stream is copied (not re-encoded) for faster processing
- Audio is encoded to AAC for compatibility
- Processing time depends on file size and audio encoding

## License

This application uses FFmpeg.wasm, which is licensed under LGPL 2.1 or later.
