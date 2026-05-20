# ⚽ Football Shirts Gallery

A modern, responsive web catalog showcasing premium football jerseys from the world's best clubs. Built with HTML, CSS, JavaScript, Bootstrap, and JSON Server.

![Football Shirts Gallery](https://via.placeholder.com/1200x600/667eea/ffffff?text=Football+Shirts+Gallery)

## 🎯 Project Overview

**Football Shirts Gallery** is a dynamic landing page/catalog that displays football jerseys in an attractive card-based layout. The project demonstrates modern web development practices including:

- Responsive design with Bootstrap 5
- Dynamic data loading with Fetch API
- Async/await JavaScript patterns
- Custom CSS animations and gradients
- Filter functionality by manufacturer
- Clean, modular code structure

## 🎨 Design Theme

**Theme:** Premium Football Jerseys Collection 2023/24

The design features:
- **Color Palette:** Purple and pink gradient backgrounds with dark navy cards
- **Typography:** 
  - **Bebas Neue** for headings (bold, sporty feel)
  - **Montserrat** for body text (clean, modern readability)
- **Custom Gradients:**
  - Primary: Purple to pink (`#667eea → #764ba2 → #f093fb`)
  - Cards: Navy to deep blue (`#1a1a2e → #16213e`)
  - Accent: Red gradient for highlights (`#e94560 → #d63447`)
- **Animations:** Smooth card hover effects, fade-in animations, wave background

## 📸 Screenshots

### Desktop View
![Desktop View](https://via.placeholder.com/1200x800/667eea/ffffff?text=Desktop+View)

### Mobile View
![Mobile View](https://via.placeholder.com/400x800/764ba2/ffffff?text=Mobile+View)

### Filter Functionality
![Filters](https://via.placeholder.com/1200x600/e94560/ffffff?text=Filter+Feature)

## 🚀 Features

### Core Features
- ✅ **12 Dynamic Cards** loaded from JSON Server
- ✅ **Responsive Design** - works on all devices
- ✅ **Filter System** - filter by manufacturer (Adidas, Nike, Puma)
- ✅ **Star Ratings** - visual rating system for each shirt
- ✅ **Stock Status** - real-time stock badges
- ✅ **Smooth Animations** - card hover effects and transitions
- ✅ **Loading State** - spinner while fetching data
- ✅ **Error Handling** - graceful error messages

### Technical Features
- Fetch API with async/await
- Modular JavaScript functions
- CSS custom properties (variables)
- Google Fonts integration
- Font Awesome icons
- Bootstrap 5 card components
- Mobile-first responsive design

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **HTML5** | Structure and semantics |
| **CSS3** | Styling, animations, gradients |
| **JavaScript (ES6+)** | Logic and interactivity |
| **Bootstrap 5.3.2** | Card components and grid system |
| **JSON Server** | Mock REST API for data |
| **Google Fonts** | Custom typography |
| **Font Awesome 6.4.2** | Icons |
| **Cloudinary** | Image hosting (in production) |

## 📦 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Step 1: Clone the Repository
```bash
git clone https://github.com/yourusername/football-shirts-gallery.git
cd football-shirts-gallery
```

### Step 2: Install JSON Server
```bash
npm install -g json-server
```

### Step 3: Start JSON Server
```bash
json-server --watch db.json --port 3000
```

You should see:
```
Resources
http://localhost:3000/footballShirts

Home
http://localhost:3000
```

### Step 4: Open the Project
Open `index.html` in your browser or use a live server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js http-server
npx http-server -p 8000
```

Then navigate to: `http://localhost:8000`

## 📁 Project Structure

```
football-shirts-gallery/
│
├── index.html          # Main HTML file
├── style.css           # Custom CSS styles
├── app.js              # JavaScript logic
├── db.json             # JSON Server database
├── README.md           # Project documentation
│
└── .gitignore          # Git ignore file
```

## 💾 Data Structure

Each shirt in `db.json` contains:

```json
{
  "id": 1,
  "teamName": "FC Barcelona",
  "season": "2023/24",
  "shirtType": "Home",
  "price": 89.99,
  "manufacturer": "Nike",
  "imageUrl": "https://cloudinary.com/...",
  "stock": true,
  "rating": 4.8,
  "description": "Classic Blaugrana stripes..."
}
```

**Properties (5+ as required):**
1. `id` - Unique identifier
2. `teamName` - Club name
3. `season` - Season year
4. `shirtType` - Home/Away/Third
5. `price` - Price in euros
6. `manufacturer` - Brand (Nike/Adidas/Puma)
7. `imageUrl` - Cloudinary image URL
8. `stock` - Availability boolean
9. `rating` - User rating (0-5)
10. `description` - Short description

## 🎨 CSS Customization

### Color Variables
```css
:root {
    --primary-color: #1a1a2e;
    --secondary-color: #16213e;
    --accent-color: #0f3460;
    --highlight-color: #e94560;
    --light-bg: #f8f9fa;
}
```

### Key CSS Features
- **Gradient Backgrounds:** Multiple layered gradients
- **Card Hover Effects:** Scale and shadow transforms
- **Animations:** FadeIn, slideUp, wave effects
- **Responsive Breakpoints:** Mobile, tablet, desktop
- **Custom Typography:** Bebas Neue + Montserrat

## 🔧 JavaScript Functions

### Main Functions

| Function | Purpose |
|----------|---------|
| `fetchShirts()` | Fetch data from JSON Server |
| `createShirtCard()` | Generate HTML for each card |
| `renderShirts()` | Render cards to DOM |
| `filterShirts()` | Filter by manufacturer |
| `generateStarRating()` | Create star rating HTML |
| `initApp()` | Initialize the application |

### Code Example
```javascript
async function fetchShirts() {
    try {
        const response = await fetch(API_URL);
        if (!response.ok) throw new Error('HTTP error');
        return await response.json();
    } catch (error) {
        console.error('Error:', error);
        return [];
    }
}
```

## 🌐 Deployment

### Deploy to Vercel

1. **Install Vercel CLI:**
```bash
npm install -g vercel
```

2. **Login to Vercel:**
```bash
vercel login
```

3. **Deploy:**
```bash
vercel
```

4. **For JSON Server (Backend):**
   - Deploy to Render, Railway, or Heroku
   - Update `API_URL` in `app.js` with production URL

### Live Demo
🔗 **[View Live Demo](https://your-project.vercel.app)**

## 📋 Code Quality Standards

✅ All code in **English**  
✅ **camelCase** naming convention  
✅ **No inline CSS** - all styles in external file  
✅ Modular, reusable functions  
✅ Clear comments and documentation  
✅ Error handling implemented  
✅ Responsive design tested  

## 🏆 Project Requirements Checklist

- [x] Minimum 10 cards (12 included)
- [x] 5+ properties per card (10 properties)
- [x] Bootstrap Cards with customization
- [x] Google Fonts (Bebas Neue, Montserrat)
- [x] Custom gradients (3+ unique gradients)
- [x] Cloudinary image hosting
- [x] JSON Server integration
- [x] Fetch API with async/await
- [x] Dynamic DOM rendering
- [x] Filter functionality
- [x] GitHub repository with commits
- [x] Deployed to Vercel
- [x] Complete README in English
- [x] Responsive design
- [x] Clean, organized code

## 🎯 Future Enhancements

- [ ] Shopping cart functionality
- [ ] Dark mode toggle
- [ ] Search bar for team names
- [ ] Sorting options (price, rating)
- [ ] Individual product pages
- [ ] Add to favorites
- [ ] Price range filter
- [ ] Smooth scroll animations

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Name](https://linkedin.com/in/yourprofile)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Bootstrap for the card components
- Google Fonts for typography
- Font Awesome for icons
- JSON Server for mock API
- Vercel for hosting

---

**Made with ⚽ and ☕ for football fans worldwide**
