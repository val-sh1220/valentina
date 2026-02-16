# Valentine's Day Website 💝

A special interactive website for Helia with a fun "Will you be my Valentine?" question, sound effects, and romantic popup!

## Setup Instructions

### Folder Structure
Create this structure in your project:
```
valentine-website/
├── index.html
└── media/
    ├── photo1.jpg
    ├── photo2.jpg
    ├── photo3.jpg
    ├── photo4.jpg
    ├── photo5.jpg
    ├── photo6.jpg
    ├── frame-photo1.jpg (cute photo for top-left corner frame)
    ├── frame-photo2.jpg (cute photo for top-right corner frame)
    ├── frame-photo3.jpg (cute photo for bottom-left corner frame)
    ├── frame-photo4.jpg (cute photo for bottom-right corner frame)
    ├── video1.mp4
    ├── video2.mp4
    ├── video3.mp4 (center/main video)
    
    ├── video4.mp4
    ├── video5.mp4
    ├── nuh-uh.mp3 (sound for "No" button)
    ├── hooray.mp3 (sound for "Yes" button)
    └── romantic-music.mp3 (romantic soundtrack after 5th "No")
```

### Steps to Deploy:

1. **Prepare your files:**
   - Use the `index.html` file provided
   - Create a folder called `media`
   - Add 6 photos for the gallery: `photo1.jpg` through `photo6.jpg`
   - Add 4 cute photos for corner frames: `frame-photo1.jpg` through `frame-photo4.jpg`
     - These can be selfies, cute moments, funny photos, etc.
     - They'll appear in tilted white frames on the first page
   - Add 5 videos: `video1.mp4` through `video5.mp4`
   - Add sound effects: `nuh-uh.mp3` and `hooray.mp3`
   - Add romantic music: `romantic-music.mp3`
   
2. **Find Sound Effects & Music:**
   - **"Nuh uh" sound**: Search on YouTube or free sound sites like:
     - freesound.org
     - mixkit.co/free-sound-effects
     - zapsplat.com
   - **"Hooray" sound**: Search for "hooray sound effect" or "celebration sound"
   - **Romantic music**: Search for "romantic instrumental music" or "love song instrumental"
     - YouTube Audio Library (royalty-free)
     - Bensound.com (free music with attribution)
     - Incompetech.com (Kevin MacLeod's music)
     - Search for soft piano, guitar, or orchestral romantic music
   - Download all as MP3 files
   - Rename them exactly as: `nuh-uh.mp3`, `hooray.mp3`, and `romantic-music.mp3`

3. **Upload to GitHub:**
   - Go to github.com and create a new repository
   - Name it something like "valentine" (make it private if you want!)
   - Upload both the `index.html` file AND the entire `media` folder with all contents
   - Go to Settings → Pages
   - Enable GitHub Pages (select main branch)
   - Your site will be live at: `https://yourusername.github.io/valentine`

4. **Create QR Code:**
   - Copy your GitHub Pages URL
   - Go to qr-code-generator.com or qr.io
   - Paste your URL and generate the QR code
   - Download and add to your postcard!

## Features:
- ✨ Personalized message: "Azizammm Helia Joon Will You Be My Valentine?"
- 🖼️ **4 photo frames** in corners with cute tilted frames (add your own photos!)
- 💕 **Decorative hearts** pulsing in all four corners of the first page
- 🎗️ **Yellow ribbon banner** at the bottom with shiny animation effect
- 🌟 **Floating hearts** continuously rising in the background on first page
- 🔊 Sound effects: "Nuh uh" when clicking No, "Hooray" when clicking Yes
- 🎵 **Romantic music** starts playing after the 5th "No" click (loops continuously)
- 🎬 Smooth transitions between pages with fade effects
- 📸 Photo gallery at the top (6 photos in grid layout)
- 🎥 Video section with featured center video + 4 surrounding videos
- 💕 Romantic popup message after 8 seconds with floating colorful hearts
- 🎉 Colorful background animations and confetti
- 😄 NO button makes YES grow bigger and moves around
- 📱 Mobile-friendly and responsive

## Photo & Video Layout:
- **First section**: 6 photos displayed in a grid
- **Second section**: 5 videos arranged with:
  - 1 large center video (video3.mp4) - auto-plays
  - 2 videos on the left side (video1.mp4, video2.mp4)
  - 2 videos on the right side (video4.mp4, video5.mp4)

## Popup Message:
After viewing the media for 8 seconds, a romantic popup appears with:
- Message: "Mohkam mohkam negahet midaram alaraghm harchizi ke neshon bede jigar - Kheiliiiiii dost daram 💕"
- Colorful floating hearts in yellow (💛), pink (💗), purple (💜), blue (💙), red (❤️)
- Click anywhere on the popup to close it

## Tips:
- Keep photo/video file sizes reasonable (photos under 2MB, videos under 50MB) for faster loading
- Supported formats: JPG, PNG for photos / MP4, MOV for videos / MP3 for sounds
- Test locally by opening `index.html` in your browser before uploading
- Make sure all file names match exactly (case-sensitive on GitHub!)
- The center video (video3.mp4) will auto-play, so choose your best video for that spot!
- **Romantic music tip**: Choose a soft, instrumental track (2-3 minutes) that loops well. It will start at 50% volume after the 5th "No" click to add a romantic atmosphere!

## Special Features Breakdown:

### First Page Decorations:
- **4 photo frames** in corners:
  - Top-left: tilted left (-8°)
  - Top-right: tilted right (8°)
  - Bottom-left: tilted right (5°)
  - Bottom-right: tilted left (-5°)
  - White borders with shadow effect
  - Perfect for cute couple photos, selfies, or special moments!
- 4 pulsing hearts behind the frames (💕💖💗💝)
- **Yellow ribbon banner** at the bottom of the screen
  - Gold gradient with shine effect
  - Decorative scalloped top edge
  - Stays visible until "Yes" is clicked
- Continuous floating hearts rising from bottom to top

### Audio Triggers:
1. Click "No" → "Nuh uh" sound plays
2. 5th "No" click → Romantic music starts (loops continuously)
3. Click "Yes" → "Hooray" sound plays, romantic music stops

## Testing Locally:
1. Put all files in the correct folder structure
2. Open `index.html` in a web browser (Chrome, Firefox, Safari, etc.)
3. Test all features before uploading to GitHub
4. Make sure sounds play when you click Yes and No

Good luck! This is going to be amazing! 🎊💕
