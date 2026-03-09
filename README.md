# Electrical Enclosure Bracket Design - Conventional -> Additive Manufacturing

We've finally reached the point where we can start learning and exploring Additive Manufacturing (AM) techniques! 😁 Super excited for this 1st project 😃

## Project overview:

Design a mounting bracket for a standard Industrial Electrical Enclosure. We'll start with as simple, cheap and easy as possible weldment and then use Topology Optimization in NX to create an optimized bracket manufactured with AM.

<img width="1178" height="814" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/0.jpg" />
<img width="960" height="1088" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/0a.jpg" />

## Project Objectives:

- Learn about weld calculations
- Practice 1D and 2D FEM and FEA
- Start practicing and applying all the theory we've learned about Additive into actual designs
- Explore Simcenter NX's Topology Optimization

## Design requirements:

- 400 × 300 × 200 mm steel electrical enclosure with a mass of 22.5 kg
- The enclosure back panel has a 4 M8 bolt pattern, 150 × 150 mm
- The enclosure is positioned such that there is 250 mm clearance in the back for cable routing and maintenance access
- The bracket bolts to 4 steel threaded anchors fixed to a wall. M10 bolt pattern, 180 × 180 mm

# Welded Bracket Design

We'll use a standard IPE80 steel I-beam profile to create a very simple welded bracket design (somewhat rigged to make the AM results more impressive 😋)

We decide on S275JR steel because it's easy to weld, cheap and there are I-Beams readily available in this material

## Hand Calculations

### I-Beam and material characteristics

<img width="1319" height="584" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/1.jpg" />

### Weld design

<img width="1228" height="1240" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/2.jpg" />
<img width="411" height="311" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/3.jpg" />

### Mounting Plate Validation

The remote mass of the Electrical Enclosure creates a bending moment on the flat Mounting Plate. That creates significant stress and strain requiring the plates to be very stiff (and thick!)

<img width="1626" height="855" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/4.jpg" />

## 3D Model

<img width="1510" height="658" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/5.jpg" />

## Welded Bracket FEA

We'll run a Linear Static Analysis of the Bracket to see how it performs. In reality a Dynamic Analysis as well as Fatigue calculations must be performed given the nature of operation of the bracket, but I already know how to do that and want to focus on AM

### FEM

<img width="1061" height="793" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/6.jpg" />

### Results

We can see that despite the stresses in the bracket being far below the Re of the material the resulting displacement if significant. And that is despite **multiple** iteration of me thickening the thing! 😅

The Strain Energy contour plot gives us an idea where material could be removed 😏

<img width="1484" height="820" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/cm_disp.gif" />
<img width="867" height="803" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/7.jpg" />
<img width="858" height="749" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/8.jpg" />

# AM Bracket Design

Now we'll use Siemcenter NX Topology Optimization application to have the software create an optimized, organic geometry specific to our boundary conditions. We'll use the result to design a bracket manufactured through Metal Powder Laser Melting process. We decide on AlSi10Mg with:

- density of 2.67 g/cm³
- Re of 230 MPa
- Rm of 340 MPa

## Topology Optimization

The simulation is so fast! We can run multiple iterations tweaking the Optimization Objectives to eek out a really min-maxed geometry! Awesome 🤩

<img width="1045" height="431" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/9.jpg" />

## 3D Design

Based on the best results from the simulation we'll design a bracket that can be 3D printed. We'll adhere to industry best practices in terms of design. To create a robust, self-supporting structure that requires minimal post-processing

<img width="1557" height="693" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/10.jpg" />
<img width="1543" height="663" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/11.jpg" />

The designed bracket has a mass of 0.86kg, that is over **7 times lighter** 😲 It looks so flimsy compared to the steel welded beast!😆 There's no way it's stiff enough! Right?!😯

<img width="1152" height="896" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/12.jpg" />

## AM Bracket FEA

An identical setup to that of the welded bracket. We'll utilize Simcenter Nastran's symmetry constraint to lighten the computational load and allow ourselves a finer mesh

<img width="1133" height="786" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/13.jpg" />

### Results

Wow at a fraction of the mass the AM bracket exhibits **3 times** lower displacement! The stresses are also comfortably below the aluminium's Re and are localized to the machined areas.

<img width="1484" height="820" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/am_disp.gif" />
<img width="1484" height="820" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/14.jpg" />
<img width="1484" height="820" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/15.jpg" />

# Conclusions

### Interactive 3D viewer
<a href="https://skfb.ly/pHtr6">
  <img width="208" height="243" alt="image" src="https://github.com/user-attachments/assets/473100b9-c1bd-45bd-81f8-abec1c653941" />
</a> 
<hr/>
<img width="878" height="1070" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/16.jpg" />
<img width="1342" height="569" alt="image" src="https://github.com/mgrzb451/AdditiveTopologyOptim-Electrical_Enclosure_Bracket/blob/main/assets/17.jpg" />

- Linear Static Analaysis even on old, underpowered hardware is very compute light (almost 1.1m elements in the AM bracket model took roughly 1min to calcualte)
- Symmetry constraint definitely impacts the fidelity of the analysis and has to be emplyed with caution
- Both brackets were designed only with static loads in mind. In real life design the fatigue aspect must absolutely be analyzed given the nature of the operation 
- Topology Optimization in Simcenter NX is spectacular! Super fast and computationaly light; allowing for multiple iterations and deep optimization of designs
- Aadditive Manufactoruing in conjunction with Topology Optimization brings phenomenal benefits in terms of design optimizations
- Post processing of AM parts (like drilling of bolt holes, and planning washer contact faces on the complex geometry) might pose a significant challenge. All steps to minimize it should therefore be taken during the design process
