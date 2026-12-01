# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE
 ### STEP 1: SET UP REFERENCE AXES & BASE GRID

1. Draw the main vertical and horizontal centerlines so that they cross at the origin (0, 0).
2. Offset the vertical centerline 50 mm to the left and 50 mm to the right, giving parallel centerlines at x = -50 and x = +50.
3. Offset the horizontal centerline 60 mm up and 60 mm down, giving horizontal lines at y = +60 and y = -60.
4. Mark the centres of the 6 outer holes:
   - Top-left: (-50, 60)
   - Top-right: (50, 60)
   - Middle-left: (-70, 0), which is 20 mm further left of x = -50.
   - Middle-right: (70, 0), which is 20 mm further right of x = +50.
   - Bottom-left: (-50, -60)
   - Bottom-right: (50, -60)
   - <img width="765" height="639" alt="image" src="https://github.com/user-attachments/assets/91b57deb-a588-41c7-8c98-97b1f4e80bde" />


### STEP 2: DRAW CENTRAL GEOMETRY

1. From the centre origin (0, 0):
   - Draw the innermost circle with a radius of R16.
   - Draw the concentric reference circles with radii R21, R32 and R40.
2. Construct the central web pattern:
   - Draw vertical parallel offset lines at x = ±3 through the centre (a total gap width of 6 mm).
   - Construct 6 radial slots (spokes) in the ring between R21 and R32.

<img width="705" height="585" alt="image" src="https://github.com/user-attachments/assets/ac2be437-cb6c-4a31-a155-cd6140c93f03" />


### STEP 3: CONSTRUCT OUTER CIRCULAR FEATURES

1. Hole circles: Draw circles of radius R15 at all 6 outer centre points.
2. Outer bosses:
   - At top-left (-50, 60), top-right (50, 60), bottom-left (-50, -60) and bottom-right (50, -60), draw outer arcs of radius R21.
   - At middle-left (-70, 0) and middle-right (70, 0), draw outer concentric circles of radius R20.

### STEP 4: CONNECT TANGENT LINES & FILLETS

1. Outer straight tangents: Draw straight lines tangent to the outer arcs, connecting:
   - The top-left arc (R21) to the middle-left arc (R20).
   - The bottom-left arc (R21) to the middle-left arc (R20).
   - The top-right arc (R21) to the middle-right arc (R20).
   - The bottom-right arc (R21) to the middle-right arc (R20).

2. Top and bottom inner fillets:
   - Create internal tangent fillets of radius R20 joining the top-left arc (R21) and the top-right arc (R21), resting smoothly against the central R40 boundary.
   - Create identical R20 internal fillets at the bottom, joining the bottom-left arc (R21) and the bottom-right arc (R21).

<img width="862" height="609" alt="image" src="https://github.com/user-attachments/assets/617f4699-7408-464f-847f-28e98ce14e0f" />


### STEP 5: FINAL CLEANUP & DIMENSIONING

1. Trim all the overlapping construction geometry so that only a clean outer boundary and the inner features remain.
2. Add the centerlines, dimensions, hatch/shading and radius annotations so the sketch matches the technical drawing.

 
 ## SKETCH
 ![image](https://user-images.githubusercontent.com/113594316/198233336-dd9f5c19-481b-486a-928a-99c32a732f89.png)

 ### OUTPUT
<img width="836" height="652" alt="image" src="https://github.com/user-attachments/assets/fe366adb-ba3f-4e25-a444-422d6a94ce52" />
<img width="1085" height="763" alt="image" src="https://github.com/user-attachments/assets/11177d41-f271-41e3-98e9-a810f15975e5" />


 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.
