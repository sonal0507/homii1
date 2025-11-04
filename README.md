# Homii - Your Dream Home Journey

A Progressive Web App (PWA) designed to help you plan, track, and simplify every step of building your dream home.

## Features

- 📱 Progressive Web App with offline support
- 🏠 Home building journey planning
- 💰 Budget tracking and management
- 📋 Step-by-step guidance
- 🎨 Modern iOS-style interface
- 📱 Mobile-optimized responsive design

## Deployment

### Deploy to Netlify

1. **Drag & Drop Method:**
   - Go to [Netlify](https://netlify.com)
   - Drag and drop the entire `homii-app` folder onto the deployment area
   - Your app will be deployed instantly

2. **Git Repository Method:**
   - Push this code to a GitHub repository
   - Connect your GitHub repository to Netlify
   - Netlify will automatically deploy your site

### Deploy to GitHub Pages

1. Create a new GitHub repository
2. Upload all files from this folder to the repository
3. Go to repository Settings → Pages
4. Select source as "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Your site will be available at `https://yourusername.github.io/repository-name`

### Deploy to Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in this directory
3. Follow the prompts to deploy

## File Structure

```
homii-app/
├── index.html          # Main application file
├── manifest.json       # PWA manifest
├── sw.js              # Service worker for offline support
├── README.md          # This file
├── .gitignore         # Git ignore rules
└── netlify.toml       # Netlify configuration (optional)
```

## Local Development

To run locally, you can use any static file server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## PWA Features

- **Offline Support:** The app works without internet connection
- **Install Prompt:** Users can install the app on their device
- **App-like Experience:** Full-screen app experience on mobile devices
- **Caching:** Fast loading with intelligent caching strategies

## Browser Support

- Chrome 67+
- Firefox 63+
- Safari 11.1+
- Edge 79+

## Technical Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript
- **PWA:** Service Worker, Web App Manifest
- **Icons:** Embedded SVG icons
- **Fonts:** Google Fonts (Inter)

## License

This project is open source and available under the [MIT License](LICENSE).