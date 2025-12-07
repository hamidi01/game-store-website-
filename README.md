# game-store-website-
A visually stunning gaming website featuring a 3D dragon that reacts to mouse movement with color-changing effects and flip-card game showcases. This project combines advanced 3D graphics with interactive UI elements for an immersive gaming experience.


🔧 Technical Implementation Details
🏗️ Architecture & Structure:
Three.js 3D Integration - Real-time 3D dragon model that rotates and changes colors based on mouse position

Dual Container Layout - Two sets of interactive flip cards arranged in cascading stacks on both sides

Bootstrap 5 Framework - Responsive grid system and components with custom styling overrides

🎨 3D & Animation System:
Interactive Dragon Model - GLTF/GLB 3D model that tracks mouse movement and changes from blue to red based on X-axis position

Dynamic Color Scheme - Real-time color updates affecting background, navbar, and cards section simultaneously

Camera Controls - Perspective camera with automatic resize handling and optimized rendering

🃏 Interactive Card System:
3D Flip Cards - Four cards per stack with individual hover effects and 180-degree flip animations

Cascading Layout - Cards positioned with increasing Z-index offsets for depth perception

Game-Specific Design - Each card features unique color schemes matching game themes:

Green: Crash Team Racing

Blue: God of War

Yellow: Red Dead Redemption 2

Red: Spider-Man

🎯 Mouse Interaction:
Real-time Dragon Rotation - Dragon head follows cursor position using vector projection calculations

Color Change Logic - Changes from blue (#1866CC) to red (#D9381E) based on mouse X-coordinate

Synchronized UI Updates - Navbar, background, and card sections update colors simultaneously

📱 Responsive Features:
Adaptive Card Layout - Cards stack vertically on mobile while maintaining flip functionality

Dynamic 3D Scene - Three.js canvas resizes proportionally across all devices

Bootstrap Breakpoints - Custom media queries for tablets and mobile devices

🎨 Visual Design:
Gradient Backgrounds - Smooth color transitions throughout the interface

Custom Scroll Effects - Progress tracking and "back to top" functionality

Animated UI Elements - Hover effects, transitions, and smooth scrolling animations

⚡ Performance Optimizations:
Efficient 3D Rendering - Single GLTF model with optimized materials and geometry

Event Debouncing - Smooth mouse tracking without performance bottlenecks

CSS Hardware Acceleration - Transform properties for fluid animations

🎮 Gaming Features:
Game Cards - Detailed game information with platform availability and descriptions

Community Integration - Social media links and newsletter subscription

Gaming-Focused Footer - Platform information, support channels, and legal sections
