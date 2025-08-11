# Maze Game Tool

A React-based maze creation and navigation tool that allows you to design mazes and explore them in a 3D wireframe view.

## Features

### Maze Editor
- **50x50 Grid**: Large grid for creating complex mazes
- **Multiple Cell Types**:
  - 🟦 Open Space - walkable areas
  - ⬛ Wall - solid barriers
  - 👹 Monster - dangerous creatures
  - 🕳️ Trap - hidden dangers  
  - 💰 Treasure - collectible items
- **Intuitive Drawing**: Click and drag to paint cells
- **Visual Player Position**: See where your character starts

### 3D Navigation
- **Wireframe Renderer**: Real-time 3D wireframe view of your maze
- **Smooth Movement**: Navigate through your maze with fluid controls
- **Multiple Control Schemes**:
  - **WASD** or **Arrow Keys** for movement
  - **Q/E** for turning left/right
- **Mini-map**: Small overview showing your current position
- **Visual Elements**: Different colored wireframes for different cell types

## Getting Started

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Start the Development Server**:
   ```bash
   npm start
   ```

3. **Open Your Browser**:
   Navigate to `http://localhost:3000`

## How to Use

### Creating a Maze
1. Start in **Editor Mode** (default)
2. Select a drawing tool from the toolbar
3. Click and drag on the grid to place cells
4. The green square shows your starting position

### Navigating Your Maze
1. Click **🎮 Navigation Mode** to switch modes
2. Use the controls to move around:
   - **W/↑**: Move forward
   - **S/↓**: Move backward  
   - **A/←**: Strafe left
   - **D/→**: Strafe right
   - **Q**: Turn left
   - **E**: Turn right
3. Use the mini-map to see your position relative to the maze

### Tips
- The maze starts with walls around the border
- You can switch between Editor and Navigation modes at any time
- The 3D view shows walls as white wireframes
- Special items (monsters, traps, treasures) appear as colored crosses
- The crosshair in the center helps with navigation

## Technical Details

- Built with **React 18** and **TypeScript**
- Real-time 3D wireframe rendering using HTML5 Canvas
- Responsive design that works on desktop and mobile
- Efficient rendering with view distance culling
- State management for seamless mode switching

## Controls Reference

| Key | Action |
|-----|--------|
| W, ↑ | Move Forward |
| S, ↓ | Move Backward |
| A, ← | Strafe Left |
| D, → | Strafe Right |
| Q | Turn Left |
| E | Turn Right |

Enjoy creating and exploring your mazes! 🎮
