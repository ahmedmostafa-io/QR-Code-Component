# QR Code Component

A clean and modern QR code card component built with HTML, CSS, and responsive design principles. This project demonstrates best practices for creating a centered, accessible card layout with contemporary styling.

![QR Code Component Preview](images/image-qr-code.png)

## 🎯 Features

- **Responsive Design** - Adapts seamlessly to different screen sizes
- **Modern Styling** - Clean, minimalist card-based UI with smooth shadows and rounded corners
- **Accessible** - Semantic HTML and proper alt text for images
- **Optimized Typography** - Uses the Outfit font family from Google Fonts for a professional look
- **Centered Layout** - Flexbox-based centering that works across all browsers
- **Custom Color Scheme** - HSL-based color variables for easy customization

## 🛠️ Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Flexbox layout, CSS variables, and modern styling techniques
- **Google Fonts** - Outfit font family for typography
- **Responsive Web Design** - Mobile-first approach with viewport meta tag

## 📂 Project Structure

```
project/
├── index.html          # Main HTML file with semantic markup
├── style.css           # Styling with CSS variables and responsive design
├── readme.md          # Project documentation
└── images/
    ├── favicon-32x32.png      # Browser tab icon
    └── image-qr-code.png      # QR code image
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No dependencies or build tools required

### Installation

1. Clone or download the repository

   ```bash
   git clone https://github.com/yourusername/qr-code-component.git
   cd project
   ```

2. Open in your browser

   ```bash
   # Simply double-click index.html or
   open index.html
   ```

3. Or use a local server (optional, for better testing)

   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Python 2
   python -m SimpleHTTPServer 8000

   # Using Node.js (with http-server installed)
   http-server
   ```

   Then navigate to `http://localhost:8000` in your browser

## 💡 How to Use

1. **Scan the QR Code** - Use your mobile device to scan the QR code displayed on the card
2. **Visit Frontend Mentor** - The QR code links to the Frontend Mentor platform where you can improve your coding skills
3. **Customize the Component** - Modify the HTML content, colors, or styling to fit your needs

## 🎨 Customization

### Change Colors

Update the CSS variables in `style.css`:

```css
:root {
  --primary-color: hsl(220, 15%, 55%); /* Text color */
  --secondary-color: hsl(212, 45%, 89%); /* Background color */
}
```

### Adjust Card Dimensions

Modify the `.container` width in `style.css`:

```css
.container {
  width: 300px; /* Change this value */
}
```

### Update Content

Edit the text in `index.html`:

```html
<h1>Your custom heading</h1>
<p>Your custom description</p>
<img src="your-qr-code.png" alt="Your description" />
```

## 📱 Responsive Behavior

The component uses a fixed 300px card width centered on the viewport, which works well on:

- **Desktop** - Centered card with ample white space
- **Tablet** - Centered card with responsive padding
- **Mobile** - Full viewport height with card visible in center

The viewport meta tag ensures proper scaling on all devices:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

## 🎓 Learning Outcomes

This project demonstrates:

- **Flexbox Layouts** - Centering content both horizontally and vertically
- **CSS Variables** - Using custom properties for maintainable styling
- **Responsive Design** - Mobile-first approach with viewport configuration
- **Semantic HTML** - Proper use of HTML elements for accessibility
- **Google Fonts Integration** - External font loading and fallback strategies
- **Modern CSS Techniques** - Box shadows, border radius, and color management

## 🏆 Frontend Mentor

This project is part of the [Frontend Mentor](https://www.frontendmentor.io) challenges. Frontend Mentor helps you improve your coding skills by building realistic projects. Challenges include:

- Design files to match
- Community feedback
- Difficulty levels from beginner to advanced

## 📄 License

This project is open source and available under the MIT License. Feel free to use, modify, and distribute as needed.

## 👤 Author

**Ahmed Mostafa** - Frontend Developer

Created as a Frontend Mentor challenge project to showcase modern web development skills.

## 🔗 Resources

- [Frontend Mentor](https://www.frontendmentor.io) - Where this challenge came from
- [MDN Web Docs](https://developer.mozilla.org/) - HTML, CSS, and responsive design reference
- [Google Fonts](https://fonts.google.com/) - Where the Outfit font comes from
- [CSS Tricks](https://css-tricks.com/) - Flexbox and modern CSS tutorials

---

**Happy Coding!** 🚀 Built with ❤️ by **Ahmed Mostafa**

If you found this helpful, consider starring this repository and checking out other Frontend Mentor solutions.
