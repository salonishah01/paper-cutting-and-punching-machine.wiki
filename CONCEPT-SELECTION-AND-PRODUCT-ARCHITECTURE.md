# Weights assigned to prioritized objectives
Objectives| Weightage
-|-|
Safe to use| 9
Accuracy| 8
Portability| 7
Use of Standard Parts| 4
Affordable| 5



# PUGH Chart
Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4
-|-|-|-|-|-|
Safe to use| 9 | + | Datum | 0 | 0
Accuracy| 8 | 0 | Datum | - | +
Portability| 7 | - | Datum | + | +
Use of Standard Parts| 4 | - | Datum | + | +
Affordability| 5 | - | Datum | + | 0
+Score| | 9 | | 12 | 27
-Score| | 16 | | 8 | 0
Total| | -7 | | 8 | 19


### The Best Concept selected is Design Idea 4


# Justification of PUGH Chart
Design Idea No| Objective | Score given | Justification
-|-|-|-|
1.|Safe to Use| 9 | Machine is completely covered. No moving part outside the machine case.
| |Accuracy| 0 | Dye has to be changed for every design.
| |Portability| -7 | Machine will be too heavy to carry.
| |Use of Standard Parts| -4 | Parts are not easily available.
| |Affordable| -5 | Parts required are costly.


Design Idea No| Objective | Score given | Justification
-|-|-|-|
3.|Safe to Use| 0 | As safe as datum as cutters are used.
| |Accuracy| -8 | Mechanical(blades) are not as accurate as lasers.
| |Portability| 7 | Machine will be lighter than datum.
| |Use of Standard Parts| 4 | Easy availability of standard parts.
| |Affordable| 5 | Parts used cost less than lase based machine.

Design Idea No| Objective | Score given | Justification
-|-|-|-|
4.|Safe to Use| 0 | As safe as datum(both use lasers).
| |Accuracy| 8 | More accurate than datum because of its sturdy moving parts.
| |Portability| 7 | Can be comfortably moved as it is compact than datum.
| |Use of Standard Parts| 4 | Supporting frame is easily available as compared to the moving arms of datum.
| |Affordable| 0 | It costs almost same as datum as both use lasers.

# Selected Design

![whatsapp image 2019-02-14 at 08 38 29 2](https://user-images.githubusercontent.com/46890852/52895376-8cba5300-31df-11e9-8752-e5dffe40fa67.jpeg)

## Clustering of sub_function and function int to sub system in glass box.

![1](https://user-images.githubusercontent.com/46932482/52944896-89b59300-3396-11e9-96c5-146f27151a4c.PNG)

## Component Hierarchy
![capture](https://user-images.githubusercontent.com/46890852/52945352-8e2e7b80-3397-11e9-8c14-05da603c493f.PNG)

## Identified Sub System List
Sl.no| Sub System Name
-|-|
1| Input
2|Cutting
3|Notification

## Interaction Details:
### Material interaction: Paper
### Energy interaction: Electrical energy, Light energy
### Data interaction: Shape to be cut, Notification at the end of process
### Spatial interaction: Mechanical movement of cutter 

Sub System 1 (Input)| | | 
-|-|-|
| |Sub System 2|Sub System 3
Energy interaction|1|0
Data interaction|1|0
Material interaction|1|0
Spatial interaction|1 |0

**Explanation**:<br>
System 1 --> System 2<br>
Energy-Electrical<br>
Data-Shape<br>
Material-Paper to be cut<br>
Spatial-Stepper motor<br>

Sub System 2(Cutting)| | | 
-|-|-|
| |Sub System 1|Sub System 3
Energy interaction|1|1
Data interaction|1|1
Material interaction|0|0
Spatial interaction|0 |0

**Explanation**:<br>
System 2 --> System 3<br>
Energy-Electrical<br>
Data-Notification<br>

System 2 --> System 1<br>
Energy-Electrical<br>
Data-Notification<br>

Sub System 3(Notification)| | | 
-|-|-|
| |Sub System 1|Sub System 2
Energy interaction|0|0
Data interaction|0|0
Material interaction|0|0
Spatial interaction|0 |0






