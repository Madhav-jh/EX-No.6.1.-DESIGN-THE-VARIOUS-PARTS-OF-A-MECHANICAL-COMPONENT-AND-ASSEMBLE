# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Autodesk Fusion 360 and create a new hybrid design. Set the document units to millimetres (mm).
2. Click Create Sketch and choose the top view (X-Y plane) to begin with the base.
3. Go to Create → Line and, at the origin, draw two mutually perpendicular lines along the X and Y axes.
Change both to construction lines, as they will be used as mirror lines later.
4. First draw two horizontal lines of 11 mm each, one on either side of the origin. Then work anticlockwise,
starting every new line from the end point of the previous one: a line towards the North-West, then one to
the North, North-East, East, South-East, South, and finally South-West, so that the last line joins back to
the starting 22 mm horizontal line. This gives an 8-sided polygon whose side lengths are set in the next
step.
5. Select Create → Sketch Dimension and, in the order the lines were drawn, assign the lengths 17.6 mm,
30.3 mm, 14.1 mm, 15.98 mm, 18.85 mm, 30.3 mm and 20 mm.
<img width="561" height="540" alt="Screenshot 2026-12-04 193532" src="https://github.com/user-attachments/assets/ec5c9d23-c715-4361-a72d-ec2e7e0111d4" />
6. In the lower left part, draw a circle of Ø3 mm using Create → Circle → Center Diameter Circle. With Sketch
Dimension, set the vertical distance between its centre and the bottom left corner to 5 mm, and its height
2
from the lower horizontal side to 4 mm.
7. Choose Create → Mirror, select the circle just drawn and use the vertical construction line as the mirror line.
Then draw a Ø3 mm circle at the top left corner. Using Create → Sketch Dimension, set its vertical
distance and its horizontal distance towards the right from the top left corner to 4 mm and 2.75 mm
respectively.
<img width="766" height="302" alt="Screenshot 2026-12-04 193546" src="https://github.com/user-attachments/assets/7a14383c-74af-4c2b-bf19-12e39042f327" />
8. Select Create → Mirror again, pick the new circle and use the same mirror line as before.
9. In the middle region, close to the left side of the polygon, draw a Ø3 mm circle. With Create → Sketch
Dimension, set its horizontal and vertical distance from that side to 7 mm and 10.3 mm. Then use Create
→ Mirror on this circle with the same mirror line.
<img width="807" height="337" alt="Screenshot 2026-12-04 193557" src="https://github.com/user-attachments/assets/3f61377d-1269-4c4f-9fd9-6376921bbd67" />
10. At the bottom right corner, below the central region, draw a Ø17 mm circle. Using Sketch Dimension, set
the vertical and horizontal distances between its nearest sides to 17.6 mm and 13 mm. Click Finish
Sketch, then choose Create → Extrude and select the base profile, making sure the circles are not
selected. In the dialog box set the operation to New Component and the distance to 3 mm. The base
component is now ready.
<img width="782" height="416" alt="Screenshot 2026-12-04 193607" src="https://github.com/user-attachments/assets/55f54d87-b09b-400d-aee4-22b66e976e34" />
11. Go to Utilities → Add-Ins → Scripts and Add-Ins and scroll down to select Spur Gear.
<img width="786" height="508" alt="Screenshot 2026-12-04 193620" src="https://github.com/user-attachments/assets/fbb17fd7-8e5c-4c6d-8ea9-b2f8b8d2f46e" />
12. In the Spur Gear dialog box, set the module to 1.125, the root fillet radius to 0.1 mm, and both the gear
thickness and the hole diameter to 3 mm. Click OK.
4
13. Select the spur gear and click Create Sketch. Choose Create → Slot → Center to Center Slot and draw a
slot with one centre at the centre of the spur gear, with the separation between centres set to 31 mm and
the diameter to 8 mm. Draw a 3 mm circle at each of the two slot centres. Click Finish Sketch, select the
slot profile leaving out the inner circles, extrude it by 3 mm and set the operation to Join. Click OK to
complete the spur component.
<img width="548" height="525" alt="Screenshot 2026-12-04 193630" src="https://github.com/user-attachments/assets/129e31e7-4f3e-467b-a7e7-382439bd7746" />
<img width="255" height="580" alt="Screenshot 2026-12-04 193642" src="https://github.com/user-attachments/assets/c81810e4-88e0-46f9-9a03-40b810c00f1d" />
<img width="383" height="291" alt="Screenshot 2026-12-04 193652" src="https://github.com/user-attachments/assets/84dbe0b4-24ae-4939-a5e9-d177910f6bb0" />
14. Click Create Sketch and choose the front plane. Draw a center to center slot of diameter 3 mm with the
distance between centres set to 31 mm. At both end centres draw concentric circles of Ø7 mm. Use
Modify → Trim to remove the unwanted parts and form the rotator part. Click Finish Sketch, then choose
Create → Extrude, extrude the profile by 3 mm and set the operation to New Component.
<img width="823" height="480" alt="Screenshot 2026-12-04 193704" src="https://github.com/user-attachments/assets/db8cd8e5-66da-4432-9a09-0f9f5e521f64" />
15. Click Create Sketch and choose the front plane. Draw a center to center slot of diameter 10 mm with the
distance between centres set to 22 mm, and draw concentric circles of Ø3 mm at both end centres.
16. From the right end centre of the slot, draw a construction line parallel to the Y-axis. It meets the upper
side of the slot at a point; from that point, draw a 1.95 mm line towards the left. From this new point, draw
a line in the North-East direction and, with Sketch Dimension, set the angle between this line and the
upper side of the slot to 157.65°. Extend the outline into a polygon of 6 sides, closed by the slot itself.
Then extrude the closing slot side to make a clamp. Click Finish Sketch, choose Create > Extrude,
extrude the profile by 3 mm and set the operation to New Component.

<img width="788" height="501" alt="Screenshot 2026-12-04 193717" src="https://github.com/user-attachments/assets/63558246-ba7d-429d-bd18-8325bb0266c2" />
<img width="852" height="516" alt="Screenshot 2026-12-04 193725" src="https://github.com/user-attachments/assets/29302f15-7389-4113-8907-37a1b7574e64" />
17. Select every component except the base component from the Browser tree and copy it with Ctrl+C, then
paste with Ctrl+V. Arrows appear around the pasted part; use them to drag the copy into place and press
Enter to confirm its position on the grid.
<img width="782" height="497" alt="Screenshot 2026-12-04 193734" src="https://github.com/user-attachments/assets/5e1c8590-e460-4c25-935c-48ebd7e0a46a" />
<img width="590" height="527" alt="Screenshot 2026-12-04 193742" src="https://github.com/user-attachments/assets/91bf5f55-b58c-4586-b07c-e0b8f0087d12" />
<img width="781" height="535" alt="Screenshot 2026-12-04 193751" src="https://github.com/user-attachments/assets/12b16b4d-ddee-4515-a9ad-b2777d91aaab" />
18. Go to Solid → Assemble → Joint. First select the bottom face of the centre hole of a spur gear, then the
hole in the middle region of the base profile, and set the motion type to Revolute. Do the same for the
other spur gear at the adjacent hole.
<img width="768" height="526" alt="Screenshot 2026-12-04 193801" src="https://github.com/user-attachments/assets/e9909e98-e603-4466-a660-7f70295d0244" />
19. Open Solid → Assemble → Joint again. First select the bottom face of the centre hole of the spanner-like
component, then the hole between the spur gears, and set the motion type to Revolute. Repeat this for its
twin at the adjacent hole.
<img width="752" height="538" alt="Screenshot 2026-12-04 193811" src="https://github.com/user-attachments/assets/4ce65d35-cc1a-4160-9ef1-7442081d8f2f" />
20. With the Joint tool, first select the bottom face of the centre hole of the clamp near the handle and then
the hole of the spanner-like profile. Next, using the Joint tool again, click the other end hole of the clamp
and then the handle hole of the spur gear. The motion type must be Revolute here too
21. Repeat the same procedure for the other clamp and click OK. Then align the gripper handles in a straight
line and select Position → Capture Position.
<img width="773" height="463" alt="Screenshot 2026-12-04 193825" src="https://github.com/user-attachments/assets/c85a950e-3cb5-4951-a006-fa5664f90598" />
<img width="788" height="537" alt="Screenshot 2026-12-04 193835" src="https://github.com/user-attachments/assets/df45d442-1fc5-4fd4-97e5-b02d0e6b54a4" />
22. Select Assemble → Motion Link, click both centres of the spur gears and, in the dialog box, choose the
Reverse option.
<img width="793" height="427" alt="Screenshot 2026-12-04 193843" src="https://github.com/user-attachments/assets/cb725b87-5e7a-4a94-a6b8-0a7ac6ebc43d" />
23. Right-click the same centre and choose Edit Motion Limits. Set the maximum and minimum rotation
angles to 0° and -40°.
24. Select Design → Drawing → From Design to generate the engineering drawing of the completed model.
25. Choose A4 as the sheet size and landscape as the orientation. Place the base view of the component on
the drawing sheet.
26. Select Projected View, click the base view and place the front, top and side views in their respective
positions.
27. Place an isometric view in an open area of the drawing sheet to represent the completed 3D model.
28. Use the Dimension tool to add the required dimensions and annotations.
29. Save the completed engineering drawing
<img width="291" height="517" alt="Screenshot 2026-12-04 193856" src="https://github.com/user-attachments/assets/42ee857f-6733-4107-aba9-ccdf89566603" />
<img width="432" height="320" alt="Screenshot 2026-12-04 193902" src="https://github.com/user-attachments/assets/f215481f-2f13-450f-9f92-158e57de69fe" />
## OUTPUT:
<img width="795" height="492" alt="Screenshot 2026-12-04 193916" src="https://github.com/user-attachments/assets/db5998bd-6872-4bae-9916-68c966c0a3f8" />
<img width="775" height="497" alt="Screenshot 2026-12-04 193925" src="https://github.com/user-attachments/assets/2d65b9bc-44e3-4418-86d4-9317b626cf56" />
## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
