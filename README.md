# 🔍 GitHub User Finder

A beautiful and modern web application to search and explore GitHub user profiles with stunning animations and a sleek dark theme.

![GitHub User Finder](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## ✨ Features

- 🎨 **Modern UI Design** - Beautiful gradient backgrounds with animated floating orbs
- 🌙 **Dark Theme** - Eye-friendly dark mode with glassmorphism effects
- 🔎 **Real-time Search** - Instant GitHub user profile lookup
- 📊 **User Statistics** - Display followers, following, and repository counts
- 📁 **Latest Repositories** - Shows user's 6 most recently updated repositories
- 📱 **Fully Responsive** - Works seamlessly on desktop, tablet, and mobile devices
- ⚡ **Smooth Animations** - Elegant fade-in, scale, and hover effects
- 🎯 **User-Friendly** - Clean interface with intuitive navigation

## 🚀 Demo
LIVE LINK:-https://sprightly-tiramisu-62e228.netlify.app/
Simply enter any GitHub username in the search bar and press Enter or click the Search button to view their profile!

**Try searching for:**
- `torvalds`
- `octocat`
- `gaearon`
- `KAMADO-999`
- Your own GitHub username!

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations and gradients
- **JavaScript (ES6+)** - Async/await for API calls
- **GitHub REST API** - Fetching user data and repositories
- **Font Awesome** - Beautiful icons

## 📁 Project Structure

```
github-user-finder/
│
├── index.html          # Main HTML file
├── style.css           # Styling and animations
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## 🎯 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/KAMADO-999/GITHUB-FINDER.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd GITHUB-FINDER
   ```

3. **Open `index.html` in your browser**
   - Simply double-click the file, or
   - Use a live server (recommended for development)

4. **Start searching!**
   - Enter a GitHub username
   - Press Enter or click the Search button
   - View user profile and repositories

## 💡 Features Breakdown

### Profile Information
- Profile avatar with hover effect
- User's full name and username
- Bio/description
- Location and join date
- Direct link to GitHub profile

### Statistics Display
- Total followers
- Total following
- Public repositories count
- Interactive stat cards with hover effects

### Additional Information
- Company/Organization
- Personal website/blog
- Twitter/X handle (if available)

### Repository Cards
- Repository name with direct link
- Description
- Primary language
- Star count
- Fork count
- Last updated date

## 🎨 Customization

### Changing Colors

Edit the CSS variables in `style.css`:

```css
:root {
  --primary-color: #a78bfa;      /* Main purple */
  --primary-dark: #8b5cf6;       /* Darker purple */
  --primary-light: #c4b5fd;      /* Lighter purple */
  --accent-color: #ec4899;       /* Pink accent */
  --bg-dark: #0f0f1e;            /* Dark background */
  --card-bg: #1a1a2e;            /* Card background */
}
```

### Adjusting Repository Count

In `script.js`, change the number of repositories displayed:

```javascript
const response = await fetch(reposUrl + "?per_page=6&sort=updated");
// Change 6 to any number you want
```

## 🔧 API Rate Limiting

GitHub API allows:
- **60 requests per hour** for unauthenticated requests
- **5000 requests per hour** for authenticated requests

For production use, consider implementing GitHub OAuth authentication.

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## 📝 Future Enhancements

- [ ] Add user authentication with GitHub OAuth
- [ ] Display user's contribution graph
- [ ] Show user's gists
- [ ] Add dark/light theme toggle
- [ ] Implement search history
- [ ] Add user comparison feature
- [ ] Show user's organizations
- [ ] Add loading skeleton screens

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Aditya Srivastava**

- GitHub: [@KAMADO-999](https://github.com/KAMADO-999)
- LinkedIn: [Aditya Srivastava](https://www.linkedin.com/in/aditya-srivastava-4ba9b5324)
- Project Link: [GitHub Finder](https://github.com/KAMADO-999/GITHUB-FINDER)

## 🙏 Acknowledgments

- GitHub REST API for providing user data
- Font Awesome for beautiful icons
- Inspiration from various GitHub profile viewers


⭐ **Star this repository if you found it helpful!**

Made with ❤️ and JavaScript by [Aditya Srivastava](https://github.com/KAMADO-999)
