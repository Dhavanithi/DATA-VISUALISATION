# 3D Scatter Plot Projection

This project shows random 3D points moving on a webpage using an HTML5 canvas.You can rotate the points using Yaw, Pitch, and Roll controls, or turn on Auto Rotate. You can also switch between two viewing modes: Orthographic and Perspective.

**What This Project Does**
Creates 1,000 random 3D points and shows them on screen
Lets you rotate the points using sliders (Yaw, Pitch, Roll)
Has an Auto Rotate option for continuous spinning
Lets you switch between Orthographic and Perspective views
Runs smoothly using animation.

**Lanuage**
-HTML
-CSSS
-JS
-Python

JSON – to store the generated points

**How It Works**

1.Create Points: A Python notebook generates 1,000 random points and saves them in data.json.
2.Load Points: When the page opens, script.js loads the points from data.json.
3.Check User Input: The sliders and Auto Rotate update the rotation angles.
4.Rotate Points: Each point is rotated using Pitch, Yaw, and Roll formulas.
5.Move Points Back: A small distance is added to each point so it stays in front of the camera.
6.Convert to 2D: The 3D points are converted into 2D screen positions using Orthographic or Perspective formulas.
7.Draw: The points are drawn as small glowing circles on the canvas.
8.Repeat: This process runs again and again for smooth animation.

**Formula Used:**

**1.Degree to Radian**
radians = degrees × (pie / 180)
**2.Orthographic Projection**
screen.x = x
screen.y = y
**3.Perspective Projection**
scale = f / (f + z)
screen.x = x × scale
screen.y = y × scale

**Files in This Project**

├── 3d.ipynb        
├── data.json        
├── index.html       
├── style.css        
└── script.js  
