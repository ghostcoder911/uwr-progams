# UWR - Unique World Robotics
## Training & Development Programs Portfolio Website

A professional, elegant, and interactive website showcasing training programs in Robotics, Embedded Systems, AI/ML, and Advanced Technologies.

## 🚀 Features

- **Modern Design**: Clean, professional interface with gradient accents and smooth animations
- **Interactive Elements**: Particle.js background animation and dynamic filtering
- **Responsive Layout**: Fully responsive design that works on all devices
- **Program Categories**: 
  - Robotics Programs
  - Embedded Systems Training
  - AI/ML/DL Workshops
  - Professional Training & Development
- **Detailed Program Information**: Each program includes duration, level, target audience, and comprehensive curriculum
- **Contact Form**: Integrated contact form for inquiries
- **Smooth Navigation**: One-page design with smooth scrolling

## 📂 Files Structure

```
UWR/Official/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript for interactivity
└── README.md          # This file
```

## 🎨 Design Highlights

- **Color Scheme**: Modern purple and indigo gradients with dark theme
- **Typography**: Inter and Poppins fonts for professional appearance
- **Animations**: Fade-in effects, hover animations, and particle background
- **Interactive Elements**: 
  - Animated particles background
  - Program filtering by category
  - Smooth scrolling navigation
  - Hover effects on cards
  - Dynamic form handling

## 📋 Program Categories

### 1. Robotics Programs
- Industry-Ready Robotics Training (featuring Unitree Go2)
- Robotics Lab Setup & Training
- 3-Day AI-ML-Robotics Workshop

### 2. Embedded Systems
- Embedded Systems Development Program
- IoT & Wireless Communication
- PCB Design & Manufacturing

### 3. AI/ML Programs
- AI Skill-Up Program
- AI Film Making Workshop

### 4. Professional Training
- Faculty Development Program (FDP)
- TeachXcelerate
- Trainathon
- AI-Robotics Trainer Capacity Building
- Short Tech Programs
- Assured Placement Program

## 🌐 Deployment to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a New Repository**
   - Go to GitHub and create a new repository
   - Name it: `uwr-programs` (or any name you prefer)
   - Make it public
   - Don't initialize with README (we have one)

2. **Upload Files**
   - Click "uploading an existing file"
   - Drag and drop: `index.html`, `styles.css`, `script.js`, `README.md`
   - Commit the files

3. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to "Pages" section
   - Under "Source", select "main" branch
   - Click Save
   - Your site will be live at: `https://yourusername.github.io/uwr-programs/`

### Method 2: Using Git Command Line

```bash
# Navigate to the Official directory
cd /home/neeraj/Documents/UWR/Official

# Initialize git repository
git init

# Add all files
git add index.html styles.css script.js README.md

# Commit files
git commit -m "Initial commit: UWR Programs Website"

# Add remote repository (replace with your GitHub repo URL)
git remote add origin https://github.com/yourusername/uwr-programs.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then enable GitHub Pages in repository settings.

### Method 3: Using GitHub Desktop

1. Open GitHub Desktop
2. File → Add Local Repository
3. Select the Official folder
4. Publish to GitHub
5. Enable Pages in repository settings

## 🔧 Customization

### Updating Contact Information

Edit `index.html` and find the contact section:

```html
<div class="info-card">
    <div class="info-icon">📧</div>
    <h3>Email Us</h3>
    <p>your-email@domain.com</p>  <!-- Update this -->
</div>
```

### Adding Social Media Links

Find the footer section in `index.html`:

```html
<div class="social-links">
    <a href="your-facebook-url" class="social-icon">📘</a>
    <a href="your-twitter-url" class="social-icon">🐦</a>
    <a href="your-linkedin-url" class="social-icon">💼</a>
    <a href="your-instagram-url" class="social-icon">📷</a>
</div>
```

### Modifying Colors

Edit `styles.css` root variables:

```css
:root {
    --primary-color: #6366f1;     /* Main purple color */
    --secondary-color: #8b5cf6;   /* Secondary purple */
    --accent-color: #ec4899;      /* Pink accent */
    /* Add your preferred colors */
}
```

### Adding/Removing Programs

In `index.html`, find the programs section and add your program card:

```html
<div class="program-card" data-category="your-category">
    <!-- Copy structure from existing cards -->
</div>
```

## 📱 Browser Support

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## 🎯 Performance

- Lightweight design
- Optimized animations
- Fast loading time
- CDN for particles.js

## 📞 Support

For questions or custom modifications, contact:
- Email: info@uniqueworldrobotics.com
- Website: [Your website URL after deployment]

## 📄 License

This website is proprietary to Unique World Robotics. All rights reserved.

## 🙏 Acknowledgments

- Particles.js for interactive background
- Google Fonts for typography
- Modern CSS techniques for animations

---

**Built with ❤️ for UWR - Transforming Education Through Technology**
