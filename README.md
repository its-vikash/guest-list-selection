
Guest List Selection App
A modern, interactive web application for managing and filtering guest lists with an elegant UI and smooth user experience.

![License-MIT-yellow](https://github.com/user-attachments/assets/23c074af-bab1-4634-99dd-c32b3d7df3b5)
![Guest-List-blue](https://github.com/user-attachments/assets/c3ee3911-50c4-4839-a9cc-2b1dac16297d)
![Version-1 1-green](https://github.com/user-attachments/assets/b41f6b50-c8ca-4bc9-8090-5fd4b850db8f)


Live Demo: https://its-vikash.github.io/guest-list-selection/

✨ Features
Interactive Guest List: View and manage your guests in a beautiful card layout

Smart Filtering: Filter guests by:

Connection type (All, Friends, Family, Professional, Acquaintances)

Location (All, Domestic, International)

Search by name

Real-time Statistics: See total guests count with breakdowns

Responsive Design: Works perfectly on desktop, tablet, and mobile devices

Visual Feedback: Color-coded connection types and clear status indicators

Smooth Animations: CSS transitions for an enhanced user experience

🎯 How to Use
View Guests: All guests are displayed in a grid layout with their details

Filter Guests:

Use the connection type buttons to filter by relationship

Use the location dropdown to filter by geographic location

Type in the search box to find guests by name

Clear Filters: Click the "Clear All" button to reset all filters

View Stats: Check the statistics panel for quick overview of your guest list

🛠️ Technologies Used
HTML5: Semantic markup structure

CSS3: Modern styling with CSS Grid, Flexbox, and custom properties

JavaScript (ES6): Interactive filtering and dynamic content updates

Font Awesome: Icons for visual elements

Google Fonts: Poppins font for typography

📁 Project Structure
text
guest-list-selection/
├── index.html          # Main HTML file
├── style.css           # All styling
├── script.js           # JavaScript functionality
└── README.md           # This documentation file
🚀 Getting Started
Option 1: Use the Live Demo
Simply visit https://its-vikash.github.io/guest-list-selection/ to use the application directly.

Option 2: Run Locally
Clone the repository

bash
git clone https://github.com/its-vikash/guest-list-selection.git
Navigate to the project directory

bash
cd guest-list-selection
Open the application

Open index.html in your web browser

Or use a local server:

bash
# Using Python
python -m http.server 8000

# Using Node.js with http-server
npx http-server
Access the app

Open your browser and go to http://localhost:8000 (or the port you specified)

📱 Responsive Design
The application is fully responsive and adapts to different screen sizes:

Desktop: 4-column grid layout

Tablet: 2-column grid layout

Mobile: 1-column grid layout

🎨 Design Highlights
Color Scheme: Professional palette with distinct colors for different connection types

Typography: Clean and modern Poppins font throughout

Card Design: Elegant guest cards with shadow effects and smooth hover states

Interactive Elements: Clear visual feedback on all interactive elements

🔧 Customization
Want to customize the guest list? Edit the script.js file and modify the guests array:

javascript
const guests = [
    {
        name: "John Doe",
        connection: "friend",
        location: "domestic",
        description: "College friend from engineering days."
    },
    // Add more guests here...
];
Connection Types Available:
friend (blue)

family (green)

professional (purple)

acquaintance (orange)

Location Options:
domestic

international

🤝 Contributing
Contributions are welcome! If you'd like to improve this project:

Fork the repository

Create a feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

📞 Contact & Support
GitHub Issues: Report a bug or request a feature

Live Demo: https://its-vikash.github.io/guest-list-selection/

🌟 Show Your Support
If you find this project useful, please consider giving it a ⭐️ on GitHub!

Made with ❤️ by Vikash
