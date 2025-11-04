# Bootstrap Basics

A comprehensive Bootstrap 5 demonstration project showcasing essential components and features commonly used in modern web development.

## Overview

This project serves as a learning resource and reference for Bootstrap 5 implementation, featuring a fully responsive demo page that demonstrates core Bootstrap components including navigation, forms, tables, images, and utility classes.

## Features

### 🧭 Responsive Navigation

- **Sticky navbar** with dark theme
- **Collapsible menu** for mobile devices
- **Active state** management for navigation links
- **Smooth scrolling** to page sections

### 📝 Registration Form

- **Grid-based layout** with responsive columns
- **Form validation** with Bootstrap validation classes
- **Required field indicators** with visual feedback
- **Custom validation messages** for user guidance

### 📊 Data Table

- **Responsive table** with horizontal scrolling on small screens
- **Striped rows** and hover effects for better readability
- **Badge components** for status indicators
- **Sample data** demonstrating real-world usage

### 🖼️ Image Components

- **Fluid banner image** that scales with container width
- **Circular profile image** with shadow effects
- **Responsive image handling** for all screen sizes

### 🎨 Bootstrap Utilities

- **Display utilities** for responsive visibility
- **Spacing utilities** for consistent margins and padding
- **Flexbox utilities** for modern layout patterns
- **Color and typography** utilities throughout

## Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Custom styling and responsive design
- **Bootstrap 5.3.3** - UI framework (loaded via CDN)
- **JavaScript** - Form validation and dynamic year display

## File Structure

```
Bootstrap Basics/
├── index.html          # Main HTML file with all components
├── styles.css          # Custom CSS for enhanced styling
└── README.md          # Project documentation (this file)
```

## Getting Started

1. **Clone or download** this repository to your local machine
2. **Open `index.html`** in your web browser
3. **Explore the components** by interacting with the form, navigation, and responsive features

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional installations required (Bootstrap loaded via CDN)

## Key Components Demonstrated

### Navigation Bar

```html
<nav class="navbar navbar-expand-md navbar-dark bg-dark sticky-top"></nav>
```

- Responsive collapsible navigation
- Dark theme with sticky positioning

### Form with Validation

```html
<form class="row g-3 needs-validation" novalidate></form>
```

- Bootstrap grid system for layout
- Built-in validation with custom feedback

### Responsive Table

```html
<div class="table-responsive">
  <table class="table table-striped table-hover"></table>
</div>
```

- Mobile-friendly with horizontal scroll
- Enhanced with striped rows and hover effects

### Utility Classes

```html
<button class="btn btn-outline-primary d-none d-md-inline-block"></button>
```

- Responsive visibility controls
- Consistent spacing and styling

## Responsive Design

The project is fully responsive and tested across:

- **Mobile devices** (< 576px)
- **Tablets** (576px - 991px)
- **Desktop screens** (992px+)

Key responsive features:

- Navigation collapses to hamburger menu on mobile
- Form fields stack vertically on small screens
- Table becomes horizontally scrollable
- Images scale appropriately
- Utility classes hide/show elements based on screen size

## Customization

### Custom CSS Variables

The `styles.css` file contains:

- Enhanced shadow effects for images
- Scroll margin adjustments for navigation
- Mobile-specific table padding optimizations

### Bootstrap Customization

You can customize Bootstrap by:

- Modifying the CDN link to use a custom Bootstrap build
- Adding custom CSS variables to override Bootstrap defaults
- Using Bootstrap's utility classes for rapid prototyping

## Browser Support

This project supports all modern browsers that are compatible with Bootstrap 5:

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Microsoft Edge (latest)

## Learning Resources

This project demonstrates concepts from:

- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)
- [Bootstrap 5 Components](https://getbootstrap.com/docs/5.3/components/)
- [Bootstrap 5 Utilities](https://getbootstrap.com/docs/5.3/utilities/)
- [Responsive Web Design Principles](https://web.dev/responsive-web-design-basics/)

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

## Contributing

Feel free to fork this project and submit pull requests for improvements or additional Bootstrap component demonstrations.
