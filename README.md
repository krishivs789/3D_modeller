# 3D Modeller

A simple interactive 3D modelling application built with Python and OpenGL. Based on the ["A 3D Modeller"](https://aosabook.org/en/500L/a-3d-modeller.html) chapter from the *Architecture of Open Source Applications: 500 Lines or Less* book by Erick Dransch, ported to **Python 3**.

## Features

- **Primitive Shapes** — Place spheres, cubes, and composite snow figures into the scene
- **Scene Graph** — Tree-based scene graph using the Composite design pattern for extensible node hierarchy
- **Trackball Rotation** — Rotate the entire scene with intuitive mouse-driven trackball controls
- **Object Selection** — Click to select objects using ray–AABB intersection testing
- **Move & Transform** — Drag selected objects, scale them up/down, and cycle through colors
- **Pan & Zoom** — Middle-click to pan, scroll wheel to zoom

## Controls

| Input | Action |
|---|---|
| **Left-click** | Select an object |
| **Left-click + drag** | Move selected object |
| **Right-click + drag** | Rotate the scene (trackball) |
| **Middle-click + drag** | Pan the scene |
| **Scroll wheel** | Zoom in/out |
| `S` | Place a new sphere |
| `C` | Place a new cube |
| `F` | Place a new snow figure |
| `↑` Arrow | Scale selected object up |
| `↓` Arrow | Scale selected object down |
| `←` Arrow | Rotate color backward |
| `→` Arrow | Rotate color forward |

## Installation

### Prerequisites

- Python 3.8+
- A system with OpenGL support

### Setup

```bash
# Clone the repository
git clone https://github.com/krishivs789/3D_modeller.git
cd 3D_modeller

# Create a virtual environment (recommended)
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## Usage

```bash
python viewer.py
```

A window will open with a sample scene containing a cube, a sphere, and a snow figure. Use the controls above to interact with the scene.

## Project Structure

```
3D_modeller/
├── viewer.py           # Main application — window, OpenGL setup, render loop
├── scene.py            # Scene management — node list, selection, operations
├── node.py             # Scene graph nodes — Sphere, Cube, SnowFigure
├── interaction.py      # User input — translates GLUT events to callbacks
├── primitive.py        # OpenGL call lists for basic shapes and grid
├── trackball.py        # Virtual trackball for 3D rotation via quaternions
├── aabb.py             # Axis-Aligned Bounding Box for ray intersection
├── transformation.py   # Utility functions for translation/scaling matrices
├── color.py            # Color palette definitions
└── requirements.txt    # Python dependencies
```

## Architecture

The application follows a clean separation of concerns:

- **Viewer** orchestrates the GLUT window, OpenGL state, and render loop
- **Scene** manages a list of nodes and handles pick/place/move/scale operations
- **Node** hierarchy (using the Composite pattern) represents objects in the scene graph
- **Interaction** captures mouse and keyboard events and dispatches them as application-level callbacks
- **Trackball** provides intuitive 3D rotation using quaternion math

Collision detection uses **Axis-Aligned Bounding Boxes (AABBs)** for fast ray-object intersection, and all rendering uses the **OpenGL fixed-function pipeline** for simplicity.

## Dependencies

- [PyOpenGL](https://pyopengl.sourceforge.net/) — Python bindings for OpenGL
- [PyOpenGL_accelerate](https://pypi.org/project/PyOpenGL-accelerate/) — Optional C-based acceleration for PyOpenGL
- [NumPy](https://numpy.org/) — Numerical computing for matrix and vector operations

## Credits

Based on the original work by **Erick Dransch** in [*The Architecture of Open Source Applications: 500 Lines or Less*](https://aosabook.org/en/500L/a-3d-modeller.html). Adapted to Python 3.

## License

This project is for educational purposes. See the [original chapter](https://aosabook.org/en/500L/a-3d-modeller.html) for licensing details.
