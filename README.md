# VLSM Calculator

A modern, user-friendly web application for calculating Variable Length Subnet Masking (VLSM) for network engineering and subnet planning.

![VLSM Calculator](src/pages/images/vlsm.png)

## 🚀 Features

- **VLSM Calculation**: Automatically calculate optimal subnet masks for multiple networks with different host requirements
- **Real-time Validation**: Input validation for IP addresses and host counts
- **Interactive UI**: Modern, responsive interface with smooth animations
- **Network Capacity Checking**: Ensures the base network can accommodate all subnet requirements
- **Export Results**: Copy subnet information to clipboard for easy sharing
- **Sorting Options**: Sort networks by host count (ascending/descending)
- **Toast Notifications**: User-friendly feedback for actions and errors

## 🛠️ Technology Stack

- **Frontend**: React 19.1.0
- **Styling**: CSS3 with custom animations
- **Icons**: React Icons (Feather icons)
- **Animations**: Framer Motion
- **Notifications**: React Toastify
- **Routing**: React Router DOM

## 📦 Installation

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CIDR
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to view the application

## 🎯 Usage

### Basic VLSM Calculation

1. **Enter Base Network Information**:
   - Input the starting IP address (default: 192.168.1.0)
   - Select the CIDR notation (default: /24)

2. **Add Network Requirements**:
   - Specify the number of networks needed
   - For each network, enter:
     - Network name (auto-generated as Network A, B, C, etc.)
     - Number of hosts required

3. **Calculate Results**:
   - Click "Calculate VLSM" to generate subnet information
   - View detailed results including:
     - Network address
     - Subnet mask
     - Broadcast address
     - First and last usable host addresses
     - Total hosts per subnet

### Advanced Features

- **Sort Networks**: Toggle between ascending and descending order by host count
- **Copy Results**: Use the copy button to export subnet information
- **Validation**: Real-time validation ensures valid IP addresses and host counts
- **Capacity Checking**: Automatic verification that the base network can accommodate all requirements

## 📁 Project Structure

```
CIDR/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── VLSMCalculator.jsx    # Main calculator component
│   │   ├── ResultsCard.jsx       # Results display component
│   │   └── Header.jsx            # Header component
│   ├── utils/
│   │   └── ipCalculator.js       # Core VLSM calculation logic
│   ├── styles/
│   │   ├── main.css              # Global styles
│   │   ├── VLSMCalculator.css    # Calculator-specific styles
│   │   └── ResultsCard.css       # Results card styles
│   ├── pages/
│   │   └── images/               # Project screenshots
│   └── App.js                    # Main application component
├── package.json
└── README.md
```

## 🔧 Available Scripts

- `npm start` - Runs the app in development mode
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App (one-way operation)

## 🌐 Deployment

The application is designed to be easily deployable to various platforms:

### Vercel (Recommended)
```bash
npm run build
# Deploy the build folder to Vercel
```

### Netlify
```bash
npm run build
# Deploy the build folder to Netlify
```

### GitHub Pages
```bash
npm run build
# Deploy the build folder to GitHub Pages
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Abdul Ahad**

## 🙏 Acknowledgments

- React team for the amazing framework
- Framer Motion for smooth animations
- React Icons for the beautiful icon set
- The networking community for feedback and suggestions

## 📞 Support

If you encounter any issues or have questions, please:

1. Check the existing issues in the repository
2. Create a new issue with detailed information
3. Include screenshots if applicable

---

**Happy Networking! 🌐**
