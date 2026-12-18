 3D Rotating Crystal

Esther Mugisha 
December 2026

1. Project Description

For my capstone project, I created an interactive 3D rotating crystal using WebGL2. The project combines several computer graphics techniques including transformations, lighting, texturing, animation, blending, transparency, and user interaction.

The project requires a browser that supports WebGL2, such as Google Chrome, Safari, Firefox, or Microsoft Edge.

2. Features

- 3D crystal made of eight triangular faces.
- Depth testing and face culling.
- Perspective camera with zoom controls.
- Ambient, diffuse, and specular lighting.
- Texture mapping using UV coordinates.
- Blending and transparency.
- Automatic rotation.
- Keyboard, mouse, and touch interaction.
- Canvas resizing and device pixel ratio support.

3. User Controls

To interact with the crystal directly, use the following controls:

| Control | Function |
| --- | --- |
| Mouse drag | Rotate the crystal manually |
| Touch drag | Rotate using a touchscreen |
| Left and right arrows | Rotate around the Y-axis |
| Up and down arrows | Rotate around the X-axis |
| Spacebar | Pause or resume automatic rotation |
| + or = | Zoom in |
| - | Zoom out |
| R | Reset camera and crystal orientation |

4. Customizing the Crystal

To change the appearance or behavior of the crystal, open the "index.html" file in a code editor such as VS Code.

Locate the corresponding function or variable to modify any of the following features according to your preferences:

- Color: Modify the RGB values in "makeCrystal()".
- Transparency: Modify the alpha value in the fragment shader.
- Rotation speed: Modify the speed in "frame()".
- Lighting: Modify the lighting values in the fragment shader.
- Camera: Modify the "cameraDistance" variable.

5. Technical Highlight

Blinn-Phong lighting gives the crystal a shiny appearance, along with texture and transparency. Delta time keeps the rotation consistent, and canvas resizing allows the crystal to maintain its shape when the browser window is resized.

6. Technologies Used

- HTML
- CSS
- JavaScript
- WebGL2
cat week15Capstone/README.md


