# Spotify Web Player Clone

A modern, responsive web-based music player that replicates the core functionality of Spotify's web interface. Built with vanilla HTML, CSS, and JavaScript, this project provides a seamless music listening experience with a familiar Spotify-like interface.

## 🎵 Features

### Core Music Player Features
- **Play/Pause Controls**: Intuitive play and pause functionality with visual feedback
- **Next/Previous Track**: Navigate through your music library seamlessly
- **Seek Bar**: Click anywhere on the progress bar to jump to specific timestamps
- **Volume Control**: Adjustable volume with mute/unmute functionality
- **Time Display**: Real-time display of current time and total duration
- **Auto-play**: Automatic playback when selecting tracks or albums

### User Interface
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Spotify-like Interface**: Familiar dark theme with green accent colors
- **Sidebar Navigation**: Collapsible sidebar with Home, Search, and Library sections
- **Album Cards**: Visual album covers with hover effects and play buttons
- **Song Library**: Organized song lists with track information and play controls
- **Modern UI**: Clean, professional design with smooth animations

### Music Organization
- **Album/Playlist Support**: Organize music into folders with metadata
- **Dynamic Loading**: Automatically loads and displays available albums
- **Track Information**: Displays song titles and artist information
- **Library Management**: Easy access to your entire music collection

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (for serving audio files)
- Music files in MP3 format

### Installation

1. **Clone or Download the Project**
   ```bash
   git clone <repository-url>
   cd spotify-duplicate
   ```

2. **Set Up Your Music Library**
   - Create folders in the `songs/` directory for each album/playlist
   - Add your MP3 files to these folders
   - Optionally add `cover.jpg` and `info.json` files for album metadata

3. **Start a Local Server**
   ```bash
   # Using Python 3
   python -m http.server 3000
   
   # Using Node.js (if you have http-server installed)
   npx http-server -p 3000
   
   # Using PHP
   php -S localhost:3000
   ```

4. **Open in Browser**
   - Navigate to `http://localhost:3000`
   - The app will automatically load your music library

### File Structure
```
spotify-duplicate/
├── index.html          # Main HTML file
├── style.css           # Main stylesheet
├── utility.css         # Utility classes
├── script.js           # JavaScript functionality
├── assets/             # Icons and images
│   ├── logo.svg
│   ├── home.svg
│   ├── search.svg
│   ├── library.svg
│   ├── playsong.svg
│   ├── pause.svg
│   ├── prevsong.svg
│   ├── nextsong.svg
│   ├── volume.svg
│   ├── mute.svg
│   └── ...
├── songs/              # Music library
│   ├── album1/
│   │   ├── song1.mp3
│   │   ├── song2.mp3
│   │   ├── cover.jpg
│   │   └── info.json
│   └── album2/
│       └── ...
└── README.md
```

## 🎛️ How to Use

### Basic Controls
- **Play/Pause**: Click the play button in the bottom player bar
- **Next Track**: Click the next button (→) to skip to the next song
- **Previous Track**: Click the previous button (←) to go back
- **Seek**: Click anywhere on the progress bar to jump to that time
- **Volume**: Use the volume slider or click the volume icon to mute/unmute

### Navigation
- **Sidebar**: Click the hamburger menu to open/close the sidebar
- **Library**: Browse your music library in the left sidebar
- **Albums**: Click on album cards to load and play that album
- **Search**: Use the search functionality (placeholder for future implementation)

### Adding Music
1. Create a new folder in the `songs/` directory
2. Add your MP3 files to the folder
3. Optionally add:
   - `cover.jpg` - Album cover image
   - `info.json` - Album metadata (title, description)

Example `info.json`:
```json
{
  "title": "Album Title",
  "description": "Album description or artist name"
}
```

## 🛠️ Technical Details

### Technologies Used
- **HTML5**: Semantic markup and audio elements
- **CSS3**: Modern styling with Flexbox and Grid
- **Vanilla JavaScript**: No frameworks, pure ES6+ JavaScript
- **Web Audio API**: For audio playback and controls

### Key Features Implementation
- **Audio Management**: Uses HTML5 Audio API for cross-browser compatibility
- **Responsive Design**: CSS media queries for mobile-first approach
- **Dynamic Content**: JavaScript fetches and displays music library
- **Event Handling**: Comprehensive event listeners for all user interactions
- **Time Formatting**: Custom function to convert seconds to MM:SS format

### Browser Compatibility
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🎨 Customization

### Styling
The app uses CSS custom properties for easy theming:
```css
:root {
    --primary-color: #1fdf64;  /* Spotify green */
    --background-color: #000000;
    --text-color: #ffffff;
}
```

### Adding New Features
The modular JavaScript structure makes it easy to add new features:
- Audio visualization
- Playlist creation
- Search functionality
- User accounts
- Social features

## 📱 Mobile Support

The app is fully responsive and works great on mobile devices:
- Touch-friendly controls
- Swipe gestures for navigation
- Optimized layout for small screens
- Mobile-optimized player controls

## 🔧 Troubleshooting

### Common Issues

**Music not playing:**
- Ensure you're running the app through a web server (not file://)
- Check that your MP3 files are valid and not corrupted
- Verify the file paths in your `songs/` directory

**Album covers not showing:**
- Make sure `cover.jpg` files are in the correct album folders
- Check that image files are valid JPG format

**Sidebar not working:**
- Ensure all SVG assets are in the `assets/` directory
- Check browser console for JavaScript errors

### Performance Tips
- Use compressed MP3 files for faster loading
- Optimize album cover images (recommended size: 300x300px)
- Consider using a CDN for better performance in production

## 🤝 Contributing

This is a learning project, but contributions are welcome:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is for educational purposes. Please respect copyright laws when adding music files.

## 🙏 Acknowledgments

- Inspired by Spotify's web player design
- Icons from various open-source icon libraries
- Built as a learning project for web development

---

**Note**: This is a personal project created for educational purposes. It's not affiliated with Spotify and should not be used for commercial purposes. 