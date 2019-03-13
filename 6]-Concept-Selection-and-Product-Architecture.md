## Weights assigned to prioritised Objectives :
### List of Objectives :-
1. Cost
2. Safety
3. Floating Ability
4. Load limitation
5. Portability
6. Use of standard parts
### Weightage for stated Objectives :-
|Objectives|Weightage|
|--|--|
|Cost|7|
|Safety|8|
|Floating Ability|9|
|Load limitation|6|
|Portability|6|
|Use of Standard Parts|7|

## PUGH Chart :
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|--|--|--|--|--|--|
|Cost|7|Datum|--|-|-|
|Safety|8|Datum|+|++|-|
|Floating Ability|9|Datum|-|-|-|
|Load limitation|6|Datum|++|++|+|
|Portability|6|Datum|-|-|-|
|Use of Standard Parts|7|Datum|-|+|-|
|+ Score|--|0|20|35|6|
|- Score|--|0|36|22|37|
|Total|--|0|-16|+13|-31|
### Justification :
<p><b>1. Design Idea [1] :</b>

|Objective|Score Given|Justification|
|--|--|--|
|Cost|Datum|--|
|Safety|Datum|--|
|Floating Ability|Datum|--|
|Load Limitation|Datum|--|
|Portability|Datum|--|--|
|Use of Standard Parts|Datum|--|
<br> 
<p><b>1. Design Idea [2] :</b>

|Objective|Score Given|Justification|
|--|--|--|
|Cost|--|Use of propellers and the dozer is expensive when compared to other designs.|
|Safety|+|The design does not involve usage of sharp parts or any thing that causes harm.|
|Floating Ability|-|Since there is a usage of dozer which might be heavy,the robot might not be able to float that easily.|
|Load Limitation|++|Since the container used, has much storage capacity,more garbage can be stored.|
|Portability|-|The robot might be heavy due to dozer.|
|Use of Standard Parts|-|Parts are not easily available.|

<br> 
<p><b>1. Design Idea [3] :</b>

|Objective|Score Given|Justification|
|--|--|--|
|Cost|-|It works on Conveyor mechanism which makes the project a bit expensive than Datum|
|Safety|++|Parts used do not cause any sort of harm.|
|Floating Ability|-|When compared to datum floating ability is less since it involves more number of parts.|
|Load Limitation|++|The container used can store enough waste without causing the robot to sink.|
|Portability|-|Since it is  larger compared to datum carrying it might be difficult.   |
|Use of Standard Parts|+|Parts used are easily available.|

<br> 
<p><b>1. Design Idea [4] :</b>

|Objective|Score Given|Justification|
|--|--|--|
|Cost|-|Use of hooks might be expensive.|
|Safety|-|Usage of hooks might be harmful when not handled carefully.|
|Floating Ability|-|Compared to datum its floating ability is less.|
|Load Limitation|+|Can store enough waste without causing the robot to sink.|
|Portability|-|Use of hooks makes them much heavier and less portable|
|Use of Standard Parts|-|Parts used are not available easily.|

<br> 

## The Best Concept Selected :
### Design No : 3
<p align="center"><img src="https://user-images.githubusercontent.com/44278020/52873438-049f6380-3175-11e9-98d0-cfa9dc4f5539.jpg" height="500" width="700">

## Clustering of Sub-function and Functions into Subsystem in glass box :
![](https://user-images.githubusercontent.com/44278020/52934325-1e5ec780-337c-11e9-81d9-adc2d22a8841.png)
  
### Identified list of Sub Systems :
1. Movement
2. Collection of waste
3. Notification
4. Control Unit

## Functional Tree vs Component hierarchy :
![Sub](https://user-images.githubusercontent.com/44278020/52934167-a55f7000-337b-11e9-89f4-1d07b40cfca9.png)
## System Interaction details table :
<p><b>1. Sub System 1</b>

|Interacts with -->|Sub System 2|Sub System 3|Sub system 4|
|--|--|--|--|
|Energy Interaction|No|No|No|
|Data Interaction|Yes|No|Yes|
|Material Interaction|Yes|No|No|
|Spatial Interaction|No|No|No|

<br>
<p><b>2. Sub System 2</b>

|Interacts with -->|Sub System 1|Sub System 3|Sub system 4|
|--|--|--|--|
|Energy Interaction|No|No|Yes|
|Data Interaction|Yes|Yes|Yes|
|Material Interaction|No|Yes|No|
|Spatial Interaction|No|No|No|

<br>
<p><b>3. Sub System 3</b>

|Interacts with -->|Sub System 1|Sub System 2|Sub System 4|
|--|--|--|--|
|Energy Interaction|No|No|No|
|Data Interaction|No|No|Yes|
|Material Interaction|No|Yes|No|
|Spatial Interaction|No|No|No|


<br>
<p><b>3. Sub System 4</b>

|Interacts with -->|Sub System 1|Sub System 2|Sub system 3|
|--|--|--|--|
|Energy Interaction|No|No|No|
|Data Interaction|No|No|Yes|
|Material Interaction|No|Yes|No|
|Spatial Interaction|No|No|No|

