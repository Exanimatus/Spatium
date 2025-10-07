# **Analysis**

---

## *Approximate idea:*

The project aims to create a physically accurate planetary simulation that serves as a foundation for modeling the journey of a rocket traveling between two celestial bodies — Entity A (Earth) and Entity B (the Moon).
The simulation will use real gravitational physics to visualize orbital motion and compute the realistic trajectory and energy requirements for space travel.

---

## *Problem being solved:*

This project addresses the challenge of determining both the optimal trajectory between two celestial bodies and the amount of energy (in joules) required for such a journey.
Unlike simple distance-based approaches, this system incorporates gravitational effects, orbital motion, and velocity changes to produce a more accurate and physically grounded result.

---

## *The benefits of the problem being solved:*

Space exploration continues to capture human curiosity and scientific ambition.
Understanding orbital mechanics and energy requirements is essential for mission planning, resource allocation, and spacecraft design.
Additionally, simulating realistic interplanetary travel can support educational purposes, scientific visualization, and even future research in optimizing space missions.
Beyond scientific value, it highlights the importance of sustainable resource use and the potential of extraterrestrial resource acquisition for humanity’s long-term technological and economic development.

---

## What I'm expecting to learn:

Through this project, I aim to develop a deeper understanding of how physics, mathematics, and computer science come together to model real-world systems. 
I expect to strengthen my programming ability in C++, gain experience with OpenGL graphics and PostgreSQL database integration, and learn how to design a modular, efficient simulation architecture. 
Beyond technical skills, I hope to build a stronger grasp of gravitational mechanics, numerical methods, and 3D visualization, ultimately learning how to create a complete, useful program that applies theory to solve a tangible problem.

---

## *How the problem will be solved:*

### *Approximate idea sub-sections:*

  #### Core Data Structures
  
  - What: Defines what a planet (or celestial body) is.
  - Function: Stores physical and visual attributes — mass, position, velocity, color, radius, etc.
  - Think of it as: The “data model” — like a struct that holds the raw information used by everything else.
  
  #### Physics Simulation
  
  - What: The math engine of the project.
  - Function: Uses Newton’s laws to calculate gravitational forces, then updates planet velocities and positions over time.
  - Think of it as: The “physics brain” that makes planets orbit realistically.
  
  #### Rendering Engine (OpenGL)
  
  - What: Handles drawing everything to the screen.
  - Function: Uses OpenGL to visualize the planets, their motion, and possibly trails.
  - Think of it as: The “graphics department” — it shows what’s happening, but doesn’t care why.
  
  #### Camera & Input
  
  - What: Manages user interaction.
  - Function: Lets you move the camera, zoom, pause, or speed up time. Handles mouse and keyboard input.
  - Think of it as: The “user control system” — you use it to look around or interact with the simulation.
  
  #### Database Management
  
  - What: Handles persistent data storage using PostgreSQL.
  - Function: Loads planet info (mass, position, etc.) from the database at startup, and can save simulation states later.
  - Think of it as: The “data provider” — it gives the simulation its starting values and optionally records results.
  
  #### Simulation Controller
  
  - What: The main orchestrator that connects everything.
  - Function: Runs the main loop — updates physics, calls rendering, processes input, repeats.
  - Think of it as: The “conductor” — keeps all other systems in sync and running in the right order.
  
  #### Utilities / Config
  
  - What: A shared toolbox of constants and helper functions.
  - Function: Provides things like the gravitational constant, time step size, math helpers, or settings.
  - Think of it as: The “support system” — simple utilities that everyone else uses but depend on nothing.

### *Technologies used within sub-sections:*

- Core Data Structures: C++ STL, GLM
- Physics Simulation: C++, GLM
- Rendering Engine: OpenGL, GLFW, GLAD, GLM, optional STB Image
- Camera & Input: GLFW, GLM
- Database Management: PostgreSQL, libpqxx (C++ binding)
- Simulation Controller: C++ (integrates physics, rendering, input, database)
- Utilities / Config: C++, optional JSON for Modern C++

### *Extra theory required:*

  #### Physics (Classical Mechanics)
  
  You’ll need to understand the basics of how objects move and interact under gravity:
  
  - Newton’s Laws of Motion — force, acceleration, and velocity relationships.
  
  - Universal Gravitation — how two masses attract each other.
  
  - Orbital Motion — how gravity creates circular or elliptical orbits.
  
  - Conservation of Energy & Momentum — helps with stable simulations.
  
  - Numerical Integration — how to update position and velocity each frame (Euler, Verlet, or Runge-Kutta methods).
  
  #### Mathematics
  
  These concepts help with both physics and rendering:
  
  - Vectors and Matrices — for position, direction, and transformations.
  
  - Vector Operations — addition, subtraction, magnitude, normalization, dot/cross product.
  
  - Basic Trigonometry — for camera rotation and orbital paths.
  
  - Coordinate Systems — world space, camera space, and screen space.
  
  - Units and Scaling — handling astronomical distances and keeping numbers stable.
  
  #### Computer Science / C++ Concepts
  
  You’ll use C++ features that help manage complexity and performance:
  
  - Classes and Objects — to represent planets, cameras, etc.
  
  - Pointers and References — for passing large objects efficiently.
  
  - Memory Management — stack vs heap, and using smart pointers (std::shared_ptr, std::unique_ptr).
  
  - Header / Source Separation — organizing code across .h and .cpp files.
  
  - CMake and Linking — building and managing multiple modules/libraries.
  
  - Performance Optimization — using const references, avoiding unnecessary copies.
  
  #### Computer Graphics (OpenGL)
  
  You don’t need to be a graphics expert, but you’ll need a foundation in how OpenGL works:
  
  - Rendering Pipeline Basics — how vertices turn into pixels.
  
  - Coordinate Spaces — model, view, projection transformations.
  
  - Shaders (GLSL) — simple vertex and fragment shaders for planets and lighting.
  
  - Camera Systems — how to move and rotate your view in 3D space.
  
  - Lighting & Materials — simple diffuse/specular lighting for realism.
  
  - Texture Mapping — applying planet textures (optional).

### *Sub-section connections and interactions:*

  ```text
  Database → Core Data ↔ Physics
                  ↓
              Renderer ← Camera/Input
                  ↑
           Simulation Controller
                  ↑
              Utilities/Config
  ```

  #### Database
  
  - Input: SQL schema, connection settings.
  - Output: Planet data (mass, position, velocity, radius, color).
  
  #### Physics
  
  - Input: Planet list (mass, position, velocity).
  - Output: Updated positions and velocities.
  
  #### Renderer
  
  - Input: Planet visuals (position, radius, color) + camera matrices.
  - Output: Rendered frame on screen.
  
  #### Input
  
  - Input: User actions (keyboard, mouse).
  - Output: Commands (camera movement, pause, speed, etc.).
  
  #### Controller
  
  - Input: All module outputs (planets, user input, settings).
  - Output: Coordinated simulation state — calls updates and renders each frame.
  
  #### Utilities
  
  - Input: None (static constants and functions).
  - Output: Shared constants (G, dt) and helper math functions.

---
