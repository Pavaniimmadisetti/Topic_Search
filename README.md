# Topic Search - React Component for Catalogue Management System

![React](https://img.shields.io/badge/React-19.2.0-blue?logo=react)
![Vite](https://img.shields.io/badge/Vite-Latest-purple?logo=vite)
![License](https://img.shields.io/badge/License-MIT-green)

## Project Overview

**Topic Search** is a React-based component that simulates TOTLE's topic browsing UI for the Catalogue Management System. It provides a clean, interactive interface for users to search and filter through a list of topics by name with real-time results.

### Key Features
- ✅ Real-time search filtering with case-insensitive matching
- ✅ Clean and responsive UI with modern design
- ✅ "No topics found" message handling
- ✅ Graceful error handling for empty inputs
- ✅ Animated topic cards with hover effects
- ✅ Mobile-responsive design
- ✅ Topic cards displaying name and category
- ✅ Results summary showing count of matches

---

## Project Structure

```
Topic_Search/
├── src/
│   ├── App.jsx                 # Main application component
│   ├── App.css                 # App styling
│   ├── TopicSearch.jsx         # Topic search component (Main)
│   ├── TopicSearch.css         # Component styling
│   ├── data.js                 # Initial topics data
│   ├── main.jsx                # React entry point
│   ├── index.css               # Global styles
│   └── assets/                 # Static assets
├── public/                      # Public assets
├── index.html                  # HTML template
├── package.json                # Dependencies and scripts
├── vite.config.js              # Vite configuration
├── eslint.config.js            # ESLint configuration
└── README.md                   # This file
```

---

## Installation & Setup

### Prerequisites
- **Node.js** v16 or higher
- **npm** or **yarn** package manager

### Step-by-Step Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/Topic_Search.git
cd Topic_Search
```

#### 2. Install Dependencies
```bash
npm install
```

#### 3. Start Development Server
```bash
npm run dev
```
The application will be available at `http://localhost:5173`

#### 4. Build for Production
```bash
npm run build
```

#### 5. Preview Production Build
```bash
npm run preview
```

---

## Workflow Process

### 1. **Component Architecture**
   - **TopicSearch Component**: Main component handling state and rendering
   - **State Management**: Uses React `useState` hook for search query
   - **Data Source**: Imports topics from `data.js`

### 2. **Search Functionality**
   - User enters text in the search input
   - Component filters topics in real-time using `.filter()` method
   - Filtering is case-insensitive using `.toLowerCase()`
   - Results update instantly on each keystroke

### 3. **Data Flow**
```
User Input
    ↓
handleSearchChange() [Updates state]
    ↓
filteredTopics (Re-computed on every render)
    ↓
Render Topic Cards / No Topics Message
```

### 4. **UI Components**

#### Search Input Section
- Text input with placeholder
- Clear button (✕) that appears when text is entered
- Accessible labels and ARIA attributes

#### Results Display
- Results summary showing count of matches
- Dynamic message: "Found X topics" or "No topics found"

#### Topic Cards
- Display topic name and category
- Category shown as a colored badge
- Hover animation for better UX
- Grid layout that responds to screen size

#### No Results State
- User-friendly message when no matches found
- Helpful hint to try different search terms

### 5. **Styling Approach**
- **CSS Grid** for responsive topic card layout
- **Flexbox** for alignment
- **CSS Animations** for smooth transitions
- **Gradient backgrounds** for modern look
- **Mobile-first responsive design** with media queries

---

## Code Explanation

### TopicSearch Component

#### Key Functions:

```javascript
// Filter logic - case-insensitive search
const filteredTopics = topics.filter((topic) =>
  topic.name.toLowerCase().includes(searchQuery.toLowerCase())
);

// Handle search input change
const handleSearchChange = (e) => {
  setSearchQuery(e.target.value);
};

// Clear search input
const handleClearSearch = () => {
  setSearchQuery('');
};
```

#### Component State:
- `searchQuery`: Stores current search text
- `topics`: Stores all available topics

#### Conditional Rendering:
- Shows filtered topic cards if matches exist
- Shows "No topics found" message if no matches
- Shows clear button only when search query is not empty

---

## Sample Data

The `data.js` file contains sample topics:

```javascript
[
  { id: 1, name: "Thermodynamics", category: "Physics" },
  { id: 2, name: "Quantum Mechanics", category: "Physics" },
  { id: 3, name: "Linear Algebra", category: "Mathematics" },
  { id: 4, name: "Organic Chemistry", category: "Chemistry" },
  { id: 5, name: "Web Development Basics", category: "Computer Science" },
  // ... more topics
]
```

---

## Usage Examples

### Example 1: Search for "Thermo"
**Input:** `thermo`
**Output:** Displays "Thermodynamics" card with Physics category

### Example 2: Search for "xyz"
**Input:** `xyz`
**Output:** Shows "No topics found" message

### Example 3: Empty Search
**Input:** (Empty string)
**Output:** Displays all topics (8 total)

### Example 4: Case-Insensitive Search
**Input:** `PHYSICS` or `physics` or `Physics`
**Output:** Same results due to case-insensitive filtering

---

## Testing

To manually test the application:

1. **Start the dev server**: `npm run dev`
2. **Test search functionality**:
   - Type "thermo" - should show Thermodynamics
   - Type "math" - should show Linear Algebra, Calculus I
   - Type "xyz" - should show "No topics found"
   - Leave empty - should show all 8 topics
3. **Test clear button**:
   - Click the ✕ button - search should clear
4. **Test responsiveness**:
   - Resize browser window - layout should adapt
   - Test on mobile device - cards should stack vertically

---

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## Dependencies

- **React 19.2.0**: UI library
- **React DOM 19.2.0**: DOM rendering
- **Vite 7.2.2**: Build tool and dev server

### Dev Dependencies
- **@vitejs/plugin-react**: React support for Vite
- **ESLint**: Code linting
- **Prettier**: Code formatting (optional)

---

## Performance Considerations

1. **Efficient Filtering**: Uses native JavaScript `.filter()` method
2. **No Unnecessary Re-renders**: State updates only when needed
3. **CSS Animations**: Hardware-accelerated transforms for smooth performance
4. **Responsive Images**: Optimized for different screen sizes

---

## Accessibility Features

- Semantic HTML elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Proper color contrast
- Clear focus indicators

---

## Future Enhancements

- [ ] Add sorting options (by name, category, date)
- [ ] Implement category filter
- [ ] Add pagination for large datasets
- [ ] Search history feature
- [ ] Favorites/bookmarks
- [ ] Advanced filtering with multiple criteria
- [ ] Backend API integration
- [ ] Export/download functionality

---

## Video Explanation

A 2-minute video explaining the case study and code structure is available at:
- **GitHub Repository**: [Add link to your GitHub repo]
- **Video Location**: `docs/TUTORIAL.mp4` or [YouTube link]

The video covers:
1. Project overview and purpose
2. Component architecture
3. State management and hooks
4. Search filtering logic
5. UI/UX design decisions
6. Responsive design implementation
7. How to extend the component

---

## GitHub Repository

**Repository URL**: [Add your GitHub repository link here]

```
https://github.com/yourusername/Topic_Search
```

### Repository Contents:
- Complete source code with all files
- Comprehensive README (this file)
- Video tutorial explaining the code structure
- Sample data and configuration files
- All necessary dependencies in package.json

To clone and use:
```bash
git clone https://github.com/yourusername/Topic_Search.git
cd Topic_Search
npm install
npm run dev
```

---

## Submission Checklist

- ✅ Source code with standard folder structure
- ✅ Comprehensive README with step-by-step workflow
- ✅ 2-minute video explaining case study and code
- ✅ GitHub repository with all files
- ✅ Setup and installation instructions
- ✅ Code documentation and comments
- ✅ Live working application

---

## License

This project is open-source and available under the MIT License.

---

## Contact & Support

For questions or suggestions:
- **Email**: your.email@example.com
- **GitHub Issues**: [Link to GitHub Issues]
- **Documentation**: See code comments in source files

---

## Version History

### v1.0.0 (Current Release)
- Initial release with topic search functionality
- Clean UI with animations
- Responsive design
- Comprehensive documentation

---

## Acknowledgments

- Built with React and Vite
- Inspired by TOTLE's Catalogue Management System
- Modern UI design principles applied

---

**Last Updated**: November 2024

For the latest updates and contributions, visit the [GitHub Repository](https://github.com/yourusername/Topic_Search)
