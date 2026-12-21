[README.md](https://github.com/user-attachments/files/36631496/README.md)
# CS330Project# CS 330 – Computational Graphics and Visualization

**Donnel Mann | Southern New Hampshire University**

## Project Overview

For my final project, I developed an interactive 3D desktop workspace using C++ and OpenGL. The scene recreates a reference photograph using low-polygon geometric shapes, textured surfaces, lighting, and camera navigation. It includes a monitor, wooden work surface, keyboard, mouse, coffee mug, books, and pencil holder. The project demonstrates how individual graphics concepts can be combined to create a complete and navigable virtual environment.

## Portfolio Artifacts

- [3D Scene ZIP folder](CS330_Final_Project.zip) – Visual Studio project, source code, textures, dependencies, and compiled Windows executable.
- [Design Decisions document](CS330_Design_Decisions.docx) – Explanation of the modeling, lighting, navigation, and programming decisions behind the scene.

To explore the project, extract the scene ZIP folder and open `CS330Content/Projects/7-1_FinalProjectMilestones/7-1_FinalProjectMilestones.sln` in Visual Studio 2022. Build and run the project, or use the included executable from the project's Debug folder while keeping the extracted project structure intact.

| Control | Action |
| --- | --- |
| W, A, S, D | Move forward, left, backward, and right |
| Q / E | Move up / down |
| Mouse movement | Change the camera orientation |
| Mouse scroll | Adjust movement speed |
| P / O | Switch between perspective and orthographic projections |
| Esc | Close the application |

## Project Reflection

### 1. How do I approach designing software?

This project helped me develop the ability to break a visual reference into smaller, manageable components. I learned to recognize how familiar objects could be represented with primitive shapes and how their scale, rotation, and placement contribute to a believable scene. For example, I combined basic meshes to construct a monitor and a coffee mug rather than attempting to model every detail individually.

My design process began with selecting a reference image and identifying its main objects. I established the geometry and layout before adding camera navigation, textures, and lighting. Working in stages made it easier to evaluate each feature and revise it without disrupting the entire scene. I can apply this approach to future software projects by separating complex requirements into smaller tasks, establishing a functional foundation, and refining the design based on testing and feedback.

### 2. How do I approach developing programs?

While developing my 3D scene, I learned to organize rendering code into reusable functions and separate responsibilities. Instead of placing every operation inside `RenderScene()`, I used dedicated functions such as `RenderMonitor()`, `RenderKeyboard()`, and `RenderMug()`. I also separated texture loading, material definitions, and light configuration into their own methods. This made the source code easier to understand and modify.

Iteration was important throughout the milestones. I adjusted object proportions, texture mapping, and lighting as the scene developed. I also refined the camera controls so that users could move along all three axes and switch between perspective and orthographic views without changing their orientation. Balancing three point lights helped preserve surface detail and distinguish materials. These experiences taught me to test individual features before integrating them and to view revisions as a normal part of development. My approach evolved from concentrating primarily on whether the code worked to considering how readable, modular, maintainable, and visually effective it was.

### 3. How can computer science help me in reaching my goals?

Computational graphics expanded my understanding of how mathematics and programming work together to produce interactive visual results. Concepts such as transformation matrices, texture coordinates, shading, and projection will give me a stronger foundation for future coursework involving graphics, simulations, and software development.

Professionally, I am interested in software development and cybersecurity. The ability to visualize complex information could be useful when designing applications that display network relationships, security events, or system activity in a way that is easier to interpret. The problem-solving and debugging strategies I practiced are also transferable to other areas of computer science. This project reinforced the importance of developing software that is not only functional, but also organized, understandable, and responsive to the needs of its users.
