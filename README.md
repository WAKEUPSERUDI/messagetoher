# Valentine's Day Slideshow ❤️

A beautiful, romantic slideshow website perfect for Valentine's Day! Features a pink theme, floating hearts, music player, and a sweet message page.

## Features

- 💕 Beautiful pink gradient theme with floating hearts animation
- 🎵 Spotify music player integration
- 📱 Mobile-friendly and responsive design
- 🖼️ Full-screen slideshow with 10 photos
- 💌 Sweet message page with romantic animation
- ⛶ Fullscreen mode option
- 🎮 Controls: Auto-play, manual navigation, keyboard & touch support

## How to Add Your Photos

1. **Add your photos** to the `photos/` folder:
   ```
   photos/
   ├── your-photo1.jpg
   ├── your-photo2.jpg
   └── ...
   ```

2. **Update the HTML** to reference your photos. Open `index.html` and find the slide section:
   ```html
   <div class="slide active">
       <img src="./photos/your-photo1.jpg" alt="Slide 1">
   </div>
   ```

3. Replace the photo filenames with your own photos (keep the `./photos/` path)

## Deployment to GitHub Pages

### Option 1: Quick Deploy

1. Create a new repository on GitHub
2. Upload all files in this folder:
   - `index.html`
   - `message.html`
   - `photos/` (entire folder with all photos)
3. Go to **Settings** → **Pages**
4. Under "Build and deployment", select `main` branch and click Save
5. Your site will be live at `https://yourusername.github.io/repo-name/`

### Option 2: Using Git CLI

```bash
# Initialize git (run in valentines-slideshow folder)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Valentine's slideshow"

# Create repository on GitHub, then add remote:
git remote add origin https://github.com/YOUR_USERNAME/valentines-slideshow.git

# Push to GitHub
git push -u origin main
```

Then enable GitHub Pages in repository settings.

## Photo Format Tips

- **Supported formats**: JPG, JPEG, PNG, GIF, WebP
- **HEIC files** need to be converted to JPG/PNG for web (use Preview on Mac or online converters)
- For best results, use photos with 16:9 or 4:3 aspect ratio
- Optimize photos for web (aim for under 500KB each for faster loading)

## Customization

### Change the Spotify Song
In `index.html`, find the Spotify iframe and replace the URL with your desired song:
```html
<iframe src="https://open.spotify.com/embed/track/YOUR_TRACK_ID?utm_source=generator" ...>
```

### Change the Sweet Message
Edit `message.html` to customize the romantic message.

## Browser Compatibility

Works on all modern browsers:
- Chrome/Edge
- Firefox
- Safari
- Mobile browsers (iOS Safari, Chrome Mobile)

---

Made with ❤️ for Valentine's Day

