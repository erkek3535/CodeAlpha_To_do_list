# To-Do List Application

A beautiful, feature-rich To-Do List web application built with vanilla HTML, CSS, and JavaScript. TaskFlow helps you manage your daily tasks with style and efficiency.

## ✨ Features

### Core Functionality
- ✅ **Add Tasks** - Quickly add new tasks with an intuitive input interface
- ✅ **Mark as Completed** - Toggle task completion with smooth animations
- ✅ **Edit Tasks** - Modify existing tasks with a beautiful modal interface
- ✅ **Delete Tasks** - Remove individual tasks or clear all completed tasks at once
- ✅ **Filter Tasks** - View all, active, or completed tasks with one click
- ✅ **Persistent Storage** - All tasks are saved to browser localStorage automatically

### User Experience
- 🎨 **Modern Dark Theme** - Professional gradient design with smooth animations
- 📊 **Real-time Statistics** - Track total, active, and completed tasks
- 📱 **Fully Responsive** - Works perfectly on desktop, tablet, and mobile devices
- ⚡ **Fast & Lightweight** - No dependencies, pure vanilla JavaScript
- 🎯 **Keyboard Shortcuts** - Press Escape to close modals
- 🔔 **Toast Notifications** - Visual feedback for all actions

## 🚀 Getting Started

### Installation

1. **Download the ZIP file** and extract it to your desired location
2. **Open with VS Code** or any code editor
3. **Launch the application** by opening `index.html` in your browser

### Quick Start

Simply double-click on `index.html` or right-click and select "Open with Browser" to start using TaskFlow immediately.

## 📁 Project Structure

```
todo-app/
├── index.html          # Main HTML structure
├── styles.css          # Complete styling and animations
├── script.js           # JavaScript logic and functionality
└── README.md           # Project documentation
```

## 🛠️ Technical Details

### Technologies Used
- **HTML5** - Semantic markup structure
- **CSS3** - Modern styling with CSS Grid, Flexbox, and animations
- **JavaScript ES6+** - Class-based architecture with modern features
- **LocalStorage API** - Client-side data persistence

### Key Concepts Implemented

#### CRUD Operations
- **Create** - Add new tasks with validation
- **Read** - Display tasks with filtering options
- **Update** - Edit task text via modal interface
- **Delete** - Remove individual or multiple tasks

#### Event Handling
- Form submission for adding tasks
- Click events for toggling, editing, and deleting
- Filter tab switching
- Modal open/close interactions
- Keyboard event handling (Escape key)

#### Local Storage
- Automatic save on every change
- Load tasks on page load
- Error handling for storage operations
- Data persistence across sessions

### Code Architecture

The application uses a **class-based architecture** with the `TaskManager` class handling all functionality:

```javascript
class TaskManager {
    constructor()           // Initialize app
    init()                 // Setup DOM and events
    addTask()              // Create new task
    toggleTask()           // Mark complete/incomplete
    deleteTask()           // Remove task
    openEditModal()        // Edit task
    clearCompleted()       // Bulk delete
    setFilter()            // Filter view
    render()               // Update UI
}
```

## 🎨 Design Features

### Visual Design
- **Color Palette** - Carefully selected colors for dark theme
- **Typography** - Inter font family for modern look
- **Spacing** - Consistent padding and margins
- **Shadows** - Layered shadows for depth
- **Gradients** - Smooth color transitions

### Animations
- Slide-in animations for new tasks
- Fade transitions for modals
- Hover effects on interactive elements
- Smooth checkbox animations
- Toast notification animations

### Responsive Design
- Mobile-first approach
- Breakpoints at 768px and 480px
- Flexible layouts with CSS Grid and Flexbox
- Touch-friendly button sizes on mobile

## 🎯 Usage Guide

### Adding a Task
1. Type your task in the input field
2. Click "Add Task" or press Enter
3. Task appears at the top of the list

### Completing a Task
1. Click the checkbox next to any task
2. Task text gets strikethrough styling
3. Statistics update automatically

### Editing a Task
1. Hover over a task to reveal action buttons
2. Click the edit (pencil) icon
3. Modify the text in the modal
4. Click "Save Changes"

### Deleting a Task
1. Hover over a task to reveal action buttons
2. Click the delete (trash) icon
3. Task is removed immediately

### Filtering Tasks
- Click "All Tasks" to view everything
- Click "Active" to see incomplete tasks
- Click "Completed" to see finished tasks

### Clearing Completed Tasks
1. Click "Clear Completed" button
2. Confirm the action in the dialog
3. All completed tasks are removed

## 🔧 Customization

### Changing Colors
Edit the CSS variables in `styles.css`:

```css
:root {
    --primary: #6366f1;
    --success: #10b981;
    --danger: #ef4444;
    /* ... more variables */
}
```

### Modifying Animations
Adjust animation timing in `styles.css`:

```css
:root {
    --transition-fast: 150ms;
    --transition-base: 250ms;
    --transition-slow: 350ms;
}
```

## 🌟 Advanced Features

### Data Persistence
Tasks are automatically saved to `localStorage` with the key `taskflow_tasks`. Data persists even after closing the browser.

### Error Handling
The application includes try-catch blocks for localStorage operations to handle quota exceeded errors and other storage issues.

### XSS Protection
All user input is escaped using `textContent` to prevent cross-site scripting attacks.

### Accessibility
- Semantic HTML elements
- ARIA labels for buttons
- Keyboard navigation support
- Focus management in modals

## 📱 Browser Support

TaskFlow works on all modern browsers:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🚀 Performance

- **No external dependencies** - Fast loading time
- **Minimal DOM manipulation** - Efficient rendering
- **Event delegation** - Optimized event handling
- **Cached DOM elements** - Reduced query operations

## 📝 License

This project is free to use for personal and commercial purposes.

## 🤝 Contributing

Feel free to fork this project and add your own features! Some ideas:
- Dark/Light theme toggle
- Task categories or tags
- Due dates and reminders
- Drag and drop reordering
- Export tasks to JSON/CSV
- Task priority levels
- Search functionality

## 💡 Tips for Competition

To stand out in the top 10:
1. **Showcase the features** - Demonstrate all CRUD operations
2. **Highlight the design** - Modern UI with smooth animations
3. **Emphasize responsiveness** - Works on all devices
4. **Mention persistence** - Data saves automatically
5. **Code quality** - Clean, well-documented code
6. **User experience** - Intuitive and enjoyable to use

## 📞 Support

If you encounter any issues or have questions, please check:
- All files are in the same directory
- Browser console for any errors
- localStorage is enabled in browser settings

---


