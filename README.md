# EX No.4.1. CUT SECTION OF SOLIDS
## DATE: 21-10-2026

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
### Step-1: Start Sketch command and Select the Plane  
1. Open Autodesk Fusion 360.
2. Create a new design file.
3. Click on Create Sketch.

<img width="296" height="370" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/768ab2f2-6e8b-4730-880c-0ae227df5c7a" />

4. Select the Top(XY) Plane.
### Step-2: Draw the Base Profile 
1. Select Sketch > Circle > Center Diameter Circle.
2. Draw a circle of diameter 50mm with origin as center point.
3. Draw another circle of radius 15mm at a point 35mm away from the origin .
4. Draw two lines using the line tool and tangent those to the 50mm diameter circle and 15mm radius circle.
5. Use a Trim tool to trim the unnecessary parts.
6. Then mirror it to the other side using the Mirror tool.
7. Click Finish Sketch.
	
<img width="410" height="513" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/2924d066-6b60-4a51-98f4-548c334ea69b" />

<img width="261" height="326" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/615092da-a161-468e-9f9b-04bcb127fca9" />
    
### Step-3: Extrude the Base Profile 
1. Select the Extrude command from the Solid toolbar.
2. Choose the profile leaving the two inner circles on sides from the sketch.
3. Enter the extrusion height as 10mm.
4. Press Enter to complete the extrusion.

<img width="454" height="806" alt="Screenshot      (82)" src="https://github.com/user-attachments/assets/8de881b5-675b-4b8a-bfd0-ac65df893985" />
  
### Step-4: Create the Central Circular Part
1. Select the top surface of the base plate and click Create Sketch.
2. Select the Center Diameter Circle tool.
3. Draw  two concentric circles at the centre of the base plate.
4. Set the outer diameter to 50 mm and the inner circle diameter to 20mm.
5. Click Finish Sketch to complete the circular profile.
### Step-5: Extruding the Circular Profile
1. Select the Extrude command.
2. Select the circular profile created in the previous step.
3. Enter 28mm as the extrusion distance.
4. Press Enter to create the raised cylindrical portion.
### Step-6: Create the Counter Bore 
1. Select the top surface of the cylindrical boss and create a new sketch.
2. Choose the Center Diameter Circle tool.
3. Draw a circle at the centre of the boss with a diameter of 30 mm..
4. Click Finish Sketch to complete the sketch.
### Step-7: Cut the Counter Bore
1. Select the Extrude command from the Solid toolbar.
2. Select the circle.
3. Change the operation to Cut.
4. Set the cutting depth to 6 mm.
5. Press Enter to create the counterbore.

 <img width="454" height="806" alt="Screenshot      (82)" src="https://github.com/user-attachments/assets/2ddc4490-afe7-448f-87de-713a32fe73ab" />
 
### Step-8:  Create the Side Hole 
1. Select the vertical side face of the central cylindrical portion.
2. Click Create Sketch and choose the Center Diameter Circle tool.
3. Draw a circle with a diameter of 6 mm.
4. Position the circle according to the given drawing, maintaining the specified 12 mm offset.
5. Click Finish Sketch.
### Step-9: Cut the Side Hole
1. Select the circular profile and choose the Extrude command.
2. Change the operation to Cut.
3. Extend the cut through the required portion of the solid.
4. Press Enter to complete the operation.
### Step-10: Create drawing file
1. Click File > New > Drawing
2. Place the section views of the projection.
3. Mark the dimensions.

## OUTPUT:

<img width="956" height="683" alt="Screenshot (93)" src="https://github.com/user-attachments/assets/9010f535-22be-4cbb-a800-f9901e855071" />

<img width="950" height="679" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/843c2233-db36-4087-aedf-3d583633765e" />


## RESULT:

Thus, the cut section for solid model is created.

