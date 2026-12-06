# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.
# DATE: 28/09/26

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS
# Software:
Fusion 360 / CAD modelling software.
# Drafting Tools / Commands:
Draw Commands: Line, Circle (Center-Radius, Center-Diameter), Arc,Trim and
Offset.
#Modify Commands:
Fillet, Mirror, Polar Array, Trim and Extend.
 
## PROCEDURE:
## Step 1: Setting Up the Workspace and Reference Axes
1. Set the drawing units to millimeters (mm) with a precision of 0.00m
2. Create a vertical centerline through the main axis of symmetry.
3.  3. Create the required horizontal reference lines with respect to the origin: the top circle center is 65 mm Above the central axis; the middle lower horizontal reference is 26 mm below the central axis; the bottom circle center is 24 mm below the middle horizontal reference, making it 50 mm below the central axis


<img width="272" height="443" alt="image" src="https://github.com/user-attachments/assets/086acc6c-01da-433b-91d5-be648739ffb5" />

## Step 2: Creating the Central Profile
1. From the main origin, create the reference circles: inner circle
  Ø40 mm (R20 mm) and outer pitch circle Ø66 mm (R33mm).
 2. Create the internal circular cutouts with radius R6 mm.
  3. Arrange the R6 mm semicircular cutouts uniformly around the central
profile using a Polar Array with 6 items.
.4. Trim the unwanted portions of the arcs to obtain the required
continuous internal star/spline profile.

<img width="299" height="389" alt="image" src="https://github.com/user-attachments/assets/7e837264-e51e-4a7f-bf49-8e413b084158" />

## Step 3: Creating the Outer Lugs and Circular Ends
1.Top Lug: At 65 mm above the center, create an inner hole of Ø20 mm (R10 mm) and an outer boundary circle of Ø32 mm (R16 mm).
2.Bottom Center Lug: At 50 mm below the main center along the vertical centerline, create an inner hole of Ø10 mm (R5 mm) and an outer arc of
Ø20 mm (R10 mm). 
3.Left and Right Lower Lugs:Locate the centers 47 mm to the left and right of the vertical centerline and 26 mm
below the main center. For the left side, use an inner hole of R7 mm and an outer curve of R10 mm
4. For the right side, use an outer curve of R10 mm with a symmetric arrangement.

<img width="291" height="511" alt="image" src="https://github.com/user-attachments/assets/392c2464-2c6d-4899-94aa-6ee9ee3c1422" />

## Step 4: Creating Connecting Tangent Arcs and Fillet
1.Upper Outer Curves:Connect the outer boundary of the top lug to the central profile
using concave arcs of R64 mm on both sides using the Tangent-Tangent-Radius (TTR)
Fillet method.
2.Lower Outer Tangent Arcs: Create the connecting fillets between the central body
and lower side lugs: left-side transition fillet R20 mm and right-side transition fillet R10 mm. 
3. Create the bottom connecting arc between the bottom center lug and the lower side
lugs using a radius of R20 mm.
##BStep 5: Trimming and Dimensioning
1. Use the Trim command to remove construction lines, overlapping arcs and unwanted internal geometric elements.
 2. Apply centerlines to all the circular holes. 3. Add the required dimensions: Ø20, Ø32, Ø40, Ø66, R64, R20, R10, R7, R6 and linear dimensions 65, 26, 24 and 47 mm.
## OUTPUT
The completed 2D mechanical sketch is obtained in the modelling software
according to the given dimensions and specifications.

<img width="338" height="368" alt="image" src="https://github.com/user-attachments/assets/c4fd016a-a1ac-4741-a2fa-ffb46464f22e" />

<img width="435" height="298" alt="image" src="https://github.com/user-attachments/assets/86e2e19a-2022-4369-bf2a-33a4464d3b2e" />

<img width="713" height="507" alt="Screenshot 2026-11-30 150306" src="https://github.com/user-attachments/assets/06fc474d-cfd1-4b54-bf52-686e6f321ac2" />

## RESULT
Thus, the given 2D sketch was successfully designed and drafted
using Fusion 360.












































