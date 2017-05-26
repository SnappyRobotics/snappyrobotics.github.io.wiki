
# Problem Statement
To develop a system that can fasten working of any hardware platform working related to Automation and Robotic system

# Abstract
Rapid prototyping has become a mainstream application in major manufacturing industries.There is huge development taking place in rapid prototyping which has allowed it to be extended for regular manufacturing application.
Rapid prototyping in the Automation & Robotics field is still an area of research . Proposed is an innovative method for rapid prototyping (RP) which has found its application in the field of Automation & Robotics. This report explains the idea of implementing (executing) RP in Automation & Robotics with the help of customized software and Development boards which actuates a hardware.
The core system includes Toradex Carrier board and Apalis T30 IT,The Snappy device is the Central System which as its own developed OS dumped in it,which have capability to interact and establish connection with different protocol devices,and providing a graphical programming language to program the hardware and control field devices.  The Software consists Nodes developed using node Red to configure the sensors, motor drivers etc which will implement Rapid Prototyping in Automation & Robotics.

# Revised Problem statement
Rapid Prototyping in Automation and Robotics.

# Market segment
As the Software system is an open source platform & the Market segment is as follows.
1. Educational institutes.
1. Researchers.
1. Developers.

# Articulation of market segment
As the Software system is an open source platform & the Market segment is as follows.
In **Educational institutes** Students who are new to programming and want projects to completed in a snap, the software provides them with a platform to do so. **Researchers**  who want their study to fasten up can use the system to setup their basic stuff and concentrate on the main work. **Developers** who wish to join hands in improving the software are free to help having some pre-requisites.

# Requirements
 - **Software:**
1. Should be a tool for wiring together hardware devices, APIs and
1.  Should Provide online services as part of the Internet of Things.
1. Should be able provides a browser-based editor that makes it easy to wire together flows using the wide range of 
    functions.
1.  A built-in library allows you to save useful functions, templates or flows for re-use
1.  Need to a cross-platform application.
1.  Should program any hardware.
1.  Should program the hardware easily and rapidly.
1.  Should be simple to understand
1. Accelerate the compile and link processing
1. robust and secured
1. program optimization,reduce hardware programming time
1. Increase efficiency,productivity
1. graphical programming language
1. The flows created in Snappy are stored using JSON which can be easily imported and exported for sharing.
 
 - **Electrical**
1. The development board should delivers very high CPU and graphic performance with minimum power consumption.
1. It  must offers a wide range of interfaces from simple GPIOs, industry standard I2C and SPI buses through
   to high speed USB 2.0 interfaces and high speed PCI Express and SATA. 
1. Should have good operational frequency
1. Board should support different Operating System as well as custom OS 
1. Should be  used in Industries.
1. Should target a wide range of applications
1. Should expose wide range of high-speed and advanced interfaces 
1. Should offer high performance and advanced graphic capabilities
1. Should support multimedia interfaces 
1. Should be safe to use

# literature survey
*Building automation system*
1. _Build automation is the process of automating the creation of a software build and the associated processes including: compiling computer source code into binary code, packaging binary code, and running automated tests. _

Creation of website and building the associated processes takes a lot of time as it should compile the source code into binary code,packaging binary code and then to run an automated tests to overcome this we need to fasten this process as to save time and this can be done by the process of Rapid Prototyping

Rapid prototyping is a technique where one can quickly prototype any system and make a full scale model that can help u visualize a system actually working and working within no time

## Requirement of Rapid prototyping.
 
Rapid prototyping helps in Realizing the Concepts before actual hardware is made it also helps in Incorporating the Changes Instantly if there is any requirement of it, It plays a very important role in Saving Cost and Time.
Customizing system is very easy to incorporate and handle,Minimizing Design Flaws is an advantage with RP

## Rapid prototyping techniques.  
The rapid prototyping techniques which are currently available in industries are:
- Stereo Lithography(SLA): SLA is based on selective polymerization of a photosensitive resin using ultraviolet light.
- Fused Deposition Modeling(FDM): FDM technique is based on melting and depositing a thin filament of thermoplastic polymer in a cross-hatching fashion to form each layer of the part.
- Laminated Object Manufacturing: In LOM process, plastic/paper layers are fused together using heat and pressure, and then cut into the desired shape with a PC-controlled laser/blade. 
- Selective Laser Sintering(SLS):In SLS process laser beam of high power melts and fuses powdered material spread on a layer.  
- 3D Printing: It is process used to create a 3D object in which layers of material are formed under control of computer to create an object.


Lots of research is going on in how to Fasten the Automation and robotic system and there is a need to work on it and develop new technologies and system.
 


# Table of Content


# Introduction

## History of Automation and Robotics Project

**Automation** is the use of various control systems for operating equipment such as machinery, processes in factories, boilers and heat treating ovens, switching on telephone networks, steering and stabilization of ships, aircraft and other applications and vehicles with minimal or reduced human intervention. Some processes have been completely automated.(wikipedia)

**Robotics** Robotics is the interdisciplinary branch of engineering and science that includes mechanical engineering, electrical engineering, computer science, and others. Robotics deals with the design, construction, operation, and use of robots,as well as computer systems for their control, sensory feedback, and information processing.(wikipedia)

The field Automation as started way behind two century,when Richard Arkwright invented the first fully automated spinning mill driven by water power, known at the time as the water frame,later many Automated devices and lot of research have taken place.Today Automation is geting integrated with various other disciplines such as Internet of Things,control systms,machine learning many more. The Automation as helped faster manufacturing to meet ever increasing demand,Beter qulatity products,avoid labour sick leave days,productivity,Replacing humans in tasks done in dangerous environments, etc.

Robotics is domain which is most interdisciplinary branch.The world robot was coined by  Czech playwright Karel Capek (pronounced "chop'ek") from the Czech word for forced labor or serf,however the first industrial modern robots were the Unimates developed by George Devol and Joe Engelberger in the late 50's and early 60's.  There is lot of research taking place focuses on kinematics and dynamics,which resulting in inventions of new robots.

## Existing methods for doing Projects

Even though Automation and Robotics are offen called together but there are different approachs involved in applying these concepts.In both the machines are expected to do some task with interacting with environment,offen people are confused with automation and robotics simply robotics is the branch of technology that deals with the design, construction, operation, and application of robots and Automation is the use of largely automatic equipment in a system of manufacturing or other production process.The automation process are robust systems which consist of PLC's,actuators,etc.which accomplished by IEC 61131-3,IEC 1131-3 industrial standards.Where as robotics are accomplishment is based on gravity of problem.The most of the simple problem are accomplished by 8-bit microcontrollers,the problems with little higher gravity are accomplished by 32-bit microprocessors and the problems with more complexity are solved using 64 bit microprocessors.what ever The complexity of the problem be,the use actuator and Sensors are depended on integration with controller.   

## Rapid prototyping

Rapid prototyping is a group of techniques used to quickly Prototype a hardware and make it working, rapid prototyping of electrical components is an area of research, many tools and software are available to achieve this.Electronics does not traditionally come under the remit of design engineers – the complexities of electronics design being a step too far for most mechanical or even electrical designers. However, electronics is becoming more accessible. The rise and rise of development boards like Raspberry Pi and Arduino, Toradex originally aimed at students and hobbyists, has resulted in new doors being opened for engineers wanting a fast and effective way of prototyping or building low volume systems.

## Is there a need for Rapid Prototyping in Automation & Robotics

Yes, there is a need in Automation & Robotics, The design of robotic mechanisms is a complex process involving geometric, kinematic,dynamic, tolerance and stress analyses. In the design of a real system, the construction of
a physical prototype is often considered. Indeed, a physical prototype helps the designer
to identify the fundamental characteristics and the potential pitfalls of the proposed
architecture. However, the design and fabrication of a prototype using traditional
techniques is rather long, tedious and costly. In this context, the availability of rapid
prototyping machines can be exploited in order to allow designers of robotic mechanisms
or other systems to build prototypes rapidly and at a low cost.   
Whether a robot is needed to prototype or a mechanism , Rapid Prototyping is the future. The concept of a Rapid Prototyping machine is no longer science fantasy with the next step forward being mass manufacturing using this technology.

## About The Project

### mechanical design development
**Rapid prototyping** is a group of techniques used to quickly fabricate a scale model of a physical part or assembly using three-dimensional computer aided design (CAD) data.Construction of the part or assembly is usually done using 3D printing or "additive layer manufacturing" technology.(wikipedia)

### Software development
**Software prototyping** is the activity of creating prototypes of software applications, i.e., incomplete versions of the software program being developed. It is an activity that can occur in software development and is comparable to prototyping as known from other fields, such as mechanical engineering or manufacturing.(wikipedia)

Rapid prototyping automation and robotics is area of research,the project Snappy brings rapid prototyping for mactronics and Software domain.Rapid prototyping has become a mainstream application in major manufacturing industries.The project aims at developing a platform for Rapid Prototyping in Industrial Automation and Robotics.Rapid prototyping finds a wide range in various segments of the market on basis of different kinds of applications. The market has been broadly classified into various categories based on the application developed. Here, the market can be divided into three segments i.e Beginners, Intermediate and Advanced. The objective is to develop a platform for the Intermediate segment.This project is about developing a Rapid Prototyping device that will help you to rapidly prototype any device one wish to, The whole Project is built on a graphical programming platform called Node Red.
As an application to implement the project Tank bot is built which will prove that system's software side can be rapidly prototyped.

## How it is solving problems.

1. The snappy software is bridge to integrate automation and robotics platform.
1. Easy to build projects both automation and robotics platform.
1. software Protableity
1. Free Snappy Application
1. Ros integration.
1. Built-in library.
1. Easy to learn.
1. Custom availability to build Nodes.

# Morphological
 - Mechanical

|NAME|OPTION 1|OPTION 2|OPTION 3|OPTION 4|
|----|--------|--------|--------|--------|
|Casing Material|Aluminium|Acrylic|Wood|galvanized steel
|Fastener|threaded fastener|clips|pins|hook-and-eye closure|

 - Electrical   

|NAME|OPTION 1|OPTION 2|OPTION 3|
|----|--------|--------|--------|
|Carrier board|Toradex|Advantech MIC-3961|Abaco CPCI-100A|
|Computer On Module|Apalis T30 IT|SMARC|Rabbit|
|Power Supply|SMPS|lead–acid battery| nickel–cadmium (NiCd)|lithium-ion (Li-ion) cells|
 

 - Software

|NAME|OPTION 1|OPTION 2|OPTION 3|
|----|--------|--------|--------|
|Programming language|C++|Javascript|Python|
|Angular-Material|Angular|BootStrap|
|Task runner for development|gulp js|Grunt|npm|
|Client-side development|Yeoman|Slush|Assemble|
|Programming Packages|Node Red|Johnny Five|Blockly|

# Packaging Design Considerations 

## Snappy Device

The motherboard of Snappy Device Already comes With Sheet metal protection ,however thick cardboard box is provided to keep the Snappy Device when it is not used.The Sheet metal enclosure protect the board form mechanical damage, exposure to weather and dirt, electromagnetic interference, etc.The Snappy Device also as built in Heat sink and CPU fan which protect form over heating.even though the device as excellent Safety Packaging features,the Aesthetics,Functionality,Cost are not compromised.

## Warehouse Robot
The controller is enclosed with Sheet metal,this Sheet metal protection helps the bot to be safe form mechanical damage, exposure to weather and dirt, electromagnetic interference, etc. The controller is completely electrically insulated.The Warehose bot also provided with standard wiring,which avoid tangling.A safety circuit is built to protect controller from variation of voltage and current.  

# Schematic design consideration 
Circuit design is the elaborate process to make an electronic circuit to satisfy a requirement. It covers simple electronic circuits to elaborate circuits that operate very large electronic systems. Simple circuit design can be done by a person, but complex circuit design requires team work and a systematic approach. The design of circuit depends upon the mind and approach of the designer. Some designers stick on too much theory while most designers are practical since the reader do not want to go deep into the theoretical aspects but wants to know how it is working and what is its purpose.

## 1. Preparation of Schematics

Circuit schematic is the combination of circuit diagram and schematics. The circuit diagram is the conventional graphical representation to show the working of the circuit while the schematics represent the use of graphic symbols in the diagram. The layout of symbols in the circuit diagram may not resemble the layout of the physical circuit. In the circuit diagram, the symbols are placed in a convenient way for easy identification of its location and working. Simplified standard symbols are used in circuit diagram to represents components. The interconnections in the circuit diagram, does not corresponds to the actual location of the components in the PCB. The circuit diagram explains how the components are connected each other and work together. The main purpose of the circuit diagram is to make PCB and for the trouble shooting or maintenance of the circuit.

_**Image of our schematic**_

## 2. Selection of components

After creating the diagram, through hand drawing or using software like CAD programme, it is necessary to select the appropriate components. To select the components, current requirement, voltage requirements, output nature etc are to be considered to meet the specific requirements. A well experienced person can select the components easily and can calculate the voltage and current requirements using Ohms law and other mathematical formula. Errors in the selection of components can be corrected during bread board testing.

List of all the components used 
1.  
1.  
1.  
1.  
1.  

## 3. Simulation
If circuit simulation software is available, it is better to simulate the working of the circuit before breadboard checking. Simulation will show the exact working of the circuit.

##  4. Bread board assembling
Bread board is the kind of prototype board with electrical connections to place components. All the components including ICs can be easily inserted into the sockets of bread board. The advantage of bread board is that, we can easily remove and replace components if the working is not perfect. Electrical connections can be made using hook up wires.

##  5. Corrections and trouble shooting
In the bread board testing, sometimes the circuit will not work or shows erratic response. These can be corrected by selecting appropriate components and changing the circuit design. If the circuit is perfect in bread board testing, we can directly go to the construction.

## 6.Construction of circuit
Construction requires a PCB and soldering procedure. PCB can be designed using the PCB design software and can be made in copper clad board using the standard PCB making protocol. Etching, Tinning, Drilling, Masking and Legend making are the different stages involved in PCB making.Click links to see PCB making and Soldering technique.

## 7. Testing and corrections
Before making many PCBs, it is better to make a Test PCB first to test the working of the circuit. Assemble the PCB as per the circuit diagram and solder them correctly. Power the circuit and test for its performance many times. If the required performance is achieved, you can make multiples of the PCB as per the requirements.

# PCB Layout Design Considerations

PCB layout is a critical part of all switching power supply designs. As there are high switching
currents and sensitive control signals in close proximity, control of the PCB layout is needed to
ensure the correct operation of the system.
It is important to use ground and power planes with high current power management devices. Dialog
recommends that you use both a ground and main system voltage plane underneath the PMIC. The
input decoupling can then decouple the planes. As both VDD and GND are planes, inductive
cancellation will provide a very low impedance path to the IC.
It is not possible to produce a set of rigid rules for layer construction within a PCB because each
design has its own requirements: it is not appropriate for Dialog to suggest which plane should be
power and which should be ground. Instead, this application note uses examples from the Dialog
PCB range to illustrate practices that have been found useful.

## 1. **Ground impedance**: 
The ground plane should have low impedance for all areas of the PCB. This will help with power
control, will improve signal quality and reduce EMI.
The use of a ground layer and flooding of other layers with multiple vias are good methods to keep
the impedance low.
Below are two PCB ground layers as examples of good and bad grounding.

## 1.** PCB layers and shapes**: 
Dialog products often have a high pin count and therefore multi-layer PCBs are required. It is
recommended that one of these layers is reserved for ground and one for the main power. For
example, when considering a six-layer reference board from Dialog, one may typically find that the
ground plane is Layer 3, and the VDD plane is Layer 4. The recommendation is that these GND and
VDD planes are adjacent.


## 1. **Reference pins**: 
The reference connections should be kept noise-free, including all reference components connected
to IREF and VREF. These should be placed as close as possible to the PMIC pins that they connect
to. They should also be placed in a ‘quiet’ area with noisy signals neither routed on the layer below,
nor too close on the same layer. Where possible, the layout should have ground on the layer below
the references. 

# Software Design Considerations
1. Each module should be short. A reasonable target is from 10 to 100 executable statements.
1. Each module should have good internal "cohesion." This refers to the logical integrity of the module's function, meaning that the purpose of the module is well-focused on a specific task.
1.Each module should be independent of all other modules. When you assemble a complete program from a bunch of modules, one module shouldn't have to know anything about the internal functioning of another. This brings up the idea of module "coupling," which we'll discuss next time.
1. A module should access the minimum amount of data. A well-defined data interface for each module is required to sew them together into a final program. This idea flies in the face of the "global variables" characteristic of BASIC and some other unstructured languages.
1. A module's complexity should be minimized. If the behavior of the module is so complex that it requires considerable explanation to comprehend, you might be better off subdividing it into a family of smaller, more understandable modules. Ever notice how much easier it is to understand short paragraphs than long ones, no matter what the subject matter?
1. Program module's are to be software tested.
1. Implement coveralls coverage test.
1. Travis check for build.
1. Dependency check using David.
1. license under GNU General Public License 3.o


# performance specifications

## Snappy Device

**Display Features**

specifications| | 
-----------|----------|
Screen Size| 7”
LCD Resolution|800 x 480
Touch Resolution| 1500 x 900
Multi Touch| 2 points with min 15mm separation
|Touch Interface| I2C|

**CPU**

specifications| |
-----------|----------|
CPU Type|ARM Cortex™-A9 
Multicore| Quad Core
CPU Clock|Up to 1.4 GHz
Floating Point Unit| VFPv3
NEON|Yes
L1 Instruction Cache| 32KByte per core
L1 Data Cache |32KByte per core
L2 Cache |1MByte

**Memory**

specifications| |
-----------|----------|
RAM|2GB DDR3L (32 Bit)
Flash|8GB eMMC (8 Bit)

**Connectivity**

specifications| |
-----------|----------|
USB | 2x Host (High Speed),1x OTG (High Speed)
GPIO| Up to 127
Ethernet|10/100/1000 Mbit IEEE1588

**Operating System**

specifications| |
-----------|----------|
Windows Embedded Compact 7|Supported
Windows Embedded Compact 2013|Supported
Embedded Linux|Supported
Preinstalled OS|Snappy OS

**Physical**

specifications| |
-----------|----------|
Size|160 x 102 x 38 mm
Temperature|0° to 70° C
Power Dissipation|1.4 - ~6 W
Minimum Availability|2025

## Warehouse Robot

specifications| |
-----------|----------|
Size|685x 466x 99.5mm
Pay Load| 120kgs
Weight|15kg
Drive System|Differential drive
Ground clearance|25 mm
Power Run Time| 2 Hours

# Approved concept (Preliminary design)

![imageedit_2_3612743884](https://cloud.githubusercontent.com/assets/16568687/26493466/5ff9e482-4237-11e7-86a6-18d1e14162d7.jpg)

# Refine Industrial design

 Refine Industrial design consist of 32 steps,they are

**- IDEA SKETCH**

 Employed at a personal level to quickly externalize thoughts using simple line-work. Also known as Thumbnail, Thinking or Napkin Sketch.

**- STUDY SKETCH**

 Used to investigate appearance, proportion and scale in greater detail than an Idea Sketch. Often supported by the loose application of tone/color.

**- REFERENTIAL SKETCH**

 Used to record images of products, objects, living creatures of any relevant observations for future reference or as a metaphor.

**- MEMORY SKETCH**

 Helps expand thoughts during the design process using mind maps, notes and annotations.

**- CODED SKETCH**

Informal coded representation that categories information to demonstrate an underlying principle or scheme.

**- INFORMATION SKETCH**

 Quickly and effectively communicates features through the use of annotation and supporting graphics. Also known as Explanatory or Talking Sketch.

**- SKETCH RENDERING**

 Clearly defined proposal produced by controlled sketching and use of color/tone to enhance detail and realism. Also known as First Concept.

**- PRESCRIPTIVE SKETCH**

 Informal sketch for the exploration of technical details such as mechanisms, manufacturing, materials and dimensions.

**- SCENARIO & STORYBOARD**

 Describes interactions between user and product, sometimes in an appropriate context.

**- LAYOUT RENDERING**

 Defines the product, proposals as a third angle orthographic projection with precise line and color.

**- PRESENTATION RENDERING**

 Contains a high level of realism to fully define product appearance as a perspective view. Particularly useful for decision making by non-designers.

**- DIAGRAM**

 Schematic representation of the operating principle of relationship between components. Also knows as a Schematic or Diagrammatic Drawing.

**- PERSPECTIVE DRAWING**

 Descriptive three-quarter view produced using a perspective drawing technique. Created using line only without the application of color or tone.

**- GEN. ARRANGEMENT DRAWING**

 Exterior view all components using line only and with sufficient detail to produce an Appearance Model if required. 
Usually drawn in third angle projection.

**- DETAIL DRAWING**

 Contains detail of components for the manufacturing product. Also known as Technical, Production or Construction Drawing.

**- TECHNICAL ILLUSTRATION**

 Communicates technical detail with a high degree of realism that is sometimes supported with symbols. Includes Exploded views.

**- SKETCH MODEL**

 Informal, relatively low definition 3D model that captures as the key characteristics of form. Also known as a Foam Model for 3D Sketch.

**- DESIGN DEVELOPMENT MODEL**

 Simple mock-up used to explore and visualize the relationships between components, cavities, interfaces, and structures. Usually produced using CAD.``

**- FUNCTIONAL MODEL**

 Captures the key functional features and underlying operating principles. Has limited or no association with the product's final appearance.

**- OPERATIONAL MODEL:**
 communicates how the product is used with the potential ergonomic evaluation.

**- APPEARANCE MODEL:**
 accurate physical representation of product appearance. Also known as a Block Model as it tends not to contain any working parts.

**- ASSEMBLY MODEL:**
 enables the evaluation and development of the methods and tools required to assemble products components.

**- PRODUCTION MODEL**
 used to evaluate and develop the location and fit a of individual components and sub-assemblies.

**- SERVICE MODEL**
 supports the development and demonstration of how a product is services and maintained.

**- EXPERIMENTAL PROTOTYPE**
 refined prototype that accurately models physical components to enable the collection of performance data for further development.

**- ALPHA PROTOTYPE**
 bring together key elements of appearance and functions for the first time. Uses of simulates production materials.

**- BETA PROTOTYPE**
 a refined evolution of an Alpha Prototype used to evaluate ongoing design changes in preparation for the final specification of all components.

**- SYSTEMS PROTOTYPE**
 integrates components specified for the production item without consideration of the appearance. used to evaluate electronic and mechanical performance.

**- FINAL HARDWARE PROTOTYPE**
 developed from the Systems Prototype as a final representation of the product's functional elements.

**- OFF-TOOL COMPONENT**
 product using the tooling and materials intended for production to enable the evaluation of material properties and appearance of components.

**- APPEARANCE PROTOTYPE**
 highly detailed representation that combines functionality with exact product appearance. Uses or simulates production 
materials.

**- PRE-PRODUCTION PROTOTYPE**
 final prototype produced using production components. Manufactures in small volumes for testing prior to full scale production.

# Production planning

## Toradex Enclosure
Components | Material | Manufacturing process
-----------|----------|----------------------
MainSheet    |Galvanized Steel| Laser cutting and sheet metal bending 
stand|Galvanized Steel| Laser cutting and sheet metal bending
sideSheet | Galvanized Steel  | Laser cutting and sheet metal bending
sideSheet2 | Galvanized Steel  | Laser cutting and sheet metal bending
cover or lid |Galvanized Steel| Laser cutting
TouchScreen_cover |Galvanized Steel|Laser cutting and sheet metal bending
LedBtnFrm |ABS or PLA| 3D Printing
 LcdCover | ABS or PLA | 3D Printing
btn | ABS or PLA | 3D Printing 

## Warehouse Bot
Components | Material | Manufacturing process
-----------|----------|----------------------
cover | Cold rolled steel | Laser cutting and sheet metal bending 
LClamp | Galvanized Steel | Laser cutting and sheet metal bending 
MotorBase| Galvanized Steel | Laser cutting and sheet metal bending
Ribs| Galvanized Steel | Laser cutting and sheet metal bending
SideCover| Cold rolled steel | Laser cutting and sheet metal bending
EncoderFeedBackGear| ABS or PLA | 3D Printing 
EncoderDrivingGear | ABS or PLA | 3D Printing 
bigTimingGear | ABS or PLA | 3D Printing
Timingpully | ABS or PLA | 3D Printing 
Bearing Housing | Acrylic | CNC
motorShaft | MS | lathe
IdelShaft | MS | lathe

**NOTE :**
For sheet metals first operation is Laser cutting followed by sheet metal bending    
 
# Identify suppliers for key components
Setting supply chain constraints
## Hardware

1. Asian hardware
Address: Madhavpura, Kamaripeth, New Hubli, Hubali-Dharwad, Karnataka 580020 

1. Oriental Hardware
Address: Chennamma circle, Hubballi 

1. Cauvery Industries
Address: Near Hosur Circle, Christian colony, Kallur Layout, Hubballi, Karnataka 580029

1. JKay Enterprises
Address: Koppikar road, Hubballi.

1. Shree Marketing
* Foam
* Acrylic Sheet
* Glass Film
* Vinyl Sheet
Address: D.N.Sooji Complex, Opp. Jain Temple, Kanchagar Galli, Hubali-Dharwad, Karnataka 580028

1. Jinendra Metals 
Address: Eureka Centre, Koppikar road, Hubballi.



## Electronics 

1. Prajay Electrotech
Address: U-51, Laxmi Complex, Neeligin Road, Neeligin Road, Hubballi, Karnataka 580029

1. New Gokhale Electronics
Address : Durgad Bail, Hubballi, Karnataka 580028

1. Vishal International
Address: #6, 1st Cross, Near Balepet Circle Kashivishwanatha Temple Street Bangalore, Bengaluru, Karnataka
560053
Phone:093418 77661

1. PC Process Private Limited
Address: V-3 (c), 14th Cross, KSSIDC Industrial Estate,Peenya 2nd Stage, Bengaluru, Karnataka 560058
Phone: 080 2836 2596

1. TronicsZone Electronic Design & PCB Design
Address: Chiranjeevi Layout, Hebbal Kempapura, Bengaluru, Karnataka
Phone:080 2333 0797

1. S.B.TECHNOLOGIES
Address: #4,9th Main road, J.C.Industrial Estate,, Kanakapura Main Road, Bengaluru, Karnataka 560062
Phone: 080 2666 2994

1. PCB Design Services - Micro CAD Services
Address: #865, 7th Main, 3rd Cross,, Hal 2nd Stage, Indiranagar,, Bengaluru, Karnataka 560008
Phone: 080 2520 2771

1. Chipware Technologies Private Limited
Address: N44, First Floor, 9th B Main Road, LIC Colony, 11th Cross, Jeevan Bima Nagar, Bengaluru, Karnataka
560075
Phone: 080 6569 4350

1. Core Technology
Address: Shop No:3, Doddagoudar Complex, Haliyal Road, Sapthapur, Dharwad, Karnataka, 580001.

## PCB
* PCB DESIGN Services I XxiLLENCE Inc., Bengaluru

* PC Process Private Limited , Bengaluru

* Techno Circuit Systems, Pune

## Colibri boards

* Toradex

* Indiamart

* Tradeindia

* esuppliersindia

## Online vendors:

1. http://nex-robotics.com/

1. https://www.rhydolabz.com/

1. http://www.evelta.com/

1. http://robu.in/

1. http://www.mgsuperlabs.co.in/

1. http://probots.co.in/

1. http://www.mouser.in/

1. http://www.protocentral.com/

1. http://shopping.kitsnspares.com/

1. http://hacktronics.co.in/

1. http://simplelabs.co.in/

1. http://campuscomponent.in/

1. http://www.ventor.co.in/

1. http://fabtolab.com/

1. http://snskart.in/

1. http://electrosome.com/

1. http://www.roboticsindia.com/

1. http://www.sunrom.com/

1. http://roboindia.com/

1. http://sumeetinstruments.com/

1. http://www.jayconsystems.com/

1. http://entesla.com/

1. http://robokits.co.in/

1. http://electroncomponents.com/

1. http://www.explorelabs.com/

1. http://robomart.com/

1. http://www.tenettech.com/

1. http://www.vishaworld.com/


# Develop marketing plan
A marketing plan is a plan that outlines our full marketing strategy for the coming year. It will include who you are marketing to, how you will market to them, and the strategies you will use to connect with customers and attract sales. The goal of the marketing plan is to outline how you will present your products and services to your target market.

1. Develop a very clear and focused insight into why a potential customer would use your business.
Rapid prototyping has become a mainstream application in major manufacturing industries.There is huge development taking place in rapid prototyping which has allowed it to be extended for regular manufacturing application.
Rapid prototyping in the Automation & Robotics field is still an area of research . Proposed is an innovative method for rapid prototyping (RP) which has found its application in the field of Automation & Robotics. This report explains the idea of implementing (executing) RP in Automation & Robotics with the help of customized software and Development boards which actuates a hardware.
All this makes our system a very unique and useful system for our customers to use.

1. Identify your target customers.
The Lead users of our system are divided into categories.
Our first Lead user are the Educational institutes where the students use our system to make their projects in minimal amount of time and also mage their projects, our next key users will be the Developers, as our system is an open source for now we invite the developers to improve the system by adding more features and improve the quality of the software system and our final users will be the Researchers, our system will help them to to minimize their system development time 
as well as their testing time because is already been tested for its working and there is zero error hence the researchers can concentrate on their research topic.

1. Identify competitors that we would be taking their competitors. 
As our system is about to release and we are targeting the customers in three different sectors i.e in Industries we would be targeting the PLC vendors, in educational institutes, we will be selling our software and overtaking their customers in software field. 

we are building our software on a open source platform and we are launching our Beta version initially, so that people can use our system and get used to it, later we will be improving our software with more and more features and we will be charging for our software.

# Pugh Matrix & Design Selected





# Detailed Design

# Choose materials  -- Final Bill of materials
**Mechanical BOM**

|Part Name|Quantity|
|-----|-----|
|Timing belt|1|
|Wheels|8|
|M3 Screw 30mm|8|
|M3 Screw 10mm|32|
|M4 Screw 10mm|58|
|M3 nut|40|
|Wing nuts|4|
|10 mm Studs|12|
|Fuse holder|2|
|Shaft|10|
|Gears|4|
|L-clamp|2|
|Heat sink fan|1|

**Electrical**

|Part Name|Quantity|
|-----|-----|
|Toradex Carrier board|1|
|Apalis T30 IT|1|
|Touch Screen|1|
|Arduino mega|1|
|Fuse|2|
|Ultrasonic sensor|2|
|Switch|1|
|Relay|1|
|USB hub|1|
|Encoders|2|
|Wifi module|1| 




# Estimation of manufacturing costs

## Electronics
|components/process               |RS        |
|---------------------------------|----------|
|Board Manufacturing cost         | 6000     |
|Assembly cost                    | 1000     |
|Accessory kit                    | 3000     |
|GPIO module                      | 1500     |
|Coating                          |   50     |
|Components soldering             |  100     |
|Other expenses                   | 1800     |

## Mechanical

|components/process      | RS             |
|------------------------|----------------|
|Case material           |  500 (per unit)|
|Machining Cost          | 2000 (per unit)|
|Laser cuting            | 2000 (per unit)|
|Bending                 |  200 (per unit)|
|3d printing             |    2 (per gram)|
|Finishing cost          | 2000 (per unit)|
|Fasteners and other misc|  150 (per unit)|
|Other expenses          |`6000           |


# Identification of lead users
The Lead users of our system are divided into categories.
Our first Lead user are the Educational institutes where the students use our system to make their projects in minimal amount of time and also mage their projects, our next key users will be the Developers, as our system is an open source for now we invite the developers to improve the system by adding more features and improve the quality of the software system and our final users will be the Researchers, our system will help them to to minimize their system development time 
as well as their testing time because is already been tested for its working and there is zero error hence the researchers can concentrate on their research topic.

# Identification of competitive products

  
# Define piece production processes

### Production of the **Main Enclosure for the Toradex Apalis T30**.
All the parts of the Enclosure are manufactured by mainly 2 process.
1. Laser Cutting.
1. Bending process.

 The part are as follows for the casing.

All the parts are designed in Solid-works software and the DXF's are created for the purpose of Laser cutting info.
All the  parts have been produced by the same process of Laser cutting and Bending process
Material used for the Casing is an Galvanized steel of 1 mm thickness.
1. Top cover lid
1. Main sheet with Logo
1. Side Plates
1. Stand
1. Touch screen holder

### Production of the **Ware house Bot.**
All the parts are designed in Solid-works software and the DXF's are created for the purpose of Laser cutting info.
All the  parts have been produced by the same process of Laser cutting and Bending process

Material used for the bot is an Cold Rolled Steel.

various parts of the bot are as follows.
1. Main top cover of bot
1.Bottom cover of bot
1. Side plate: There are 2 such plates on right and left side of the bot which is made up of Aluminium Material, this is mainly to hold the shafts which will be connect to wheels and motor, this is manufactured by Laser cutting to get the profile then Drilling process was taken ahead for the shafts to hold up, later drilling an tapping was done for the Screw.
1. Ribs: This is the main part as it distributes the strength of the load equally throughout the bot. 
1. Shafts: Manufactured with the EN8 material, this is manufactured by Lathe machine and surface milling is also done for the key way.


# Testing plan

# Software
###  Travis
 Travis CI is a hosted, distributed continuous integration service used to build and test software projects hosted at 
 GitHub. Open source projects may be tested at no charge via travis-ci.org.

### Coveralls
Coveralls is a web service to help you track your code coverage over time, and ensure that all your new code is fully covered.

### David
David gets you an overview of your project dependencies, the version you use and the latest available, so you can quickly see what's drifting. Then it's all boiled down into a badge showing the current status, which you can below.

### snyk
- Automatically test your applications dependencies
- Fix security risks with upgrades and patches
- Prevent you from adding vulnerable dependencies
- Stay alert about new vulnerabilities

## snappy-logic-nodes
### Tools used
- Travis CI
- COVERALLS
- david-dm dependency test
- snyk vulnerabilities test

###  Travis 
![tri](https://cloud.githubusercontent.com/assets/16568687/26499933/d715358e-4251-11e7-80a8-e69f51459428.PNG)
### Coveralls
![coveralls](https://cloud.githubusercontent.com/assets/16568687/26498926/5e55c5b2-424e-11e7-8293-4f1a9a805c64.PNG)
### David
![dev](https://cloud.githubusercontent.com/assets/16568687/26499108/023adf50-424f-11e7-9050-2b2d67636f84.PNG)
![dev2](https://cloud.githubusercontent.com/assets/16568687/26499107/0210825a-424f-11e7-994f-2e9084e39025.PNG)
### Snyk vulnerabilities test
![var](https://cloud.githubusercontent.com/assets/16568687/26500428/8a69c112-4253-11e7-8204-3d02ff57207f.PNG)

## snappy-io-nodes
###  Travis 
![tri-io](https://cloud.githubusercontent.com/assets/16568687/26500918/80c93208-4255-11e7-9a2a-486fd6c6ae20.PNG)
### Coveralls
![coveralls-io](https://cloud.githubusercontent.com/assets/16568687/26500917/80c7493e-4255-11e7-83e1-edfebc563879.PNG)
### David
![dep-io](https://cloud.githubusercontent.com/assets/16568687/26500916/80c7125c-4255-11e7-9a0d-448762c72913.PNG)
![dep-io2](https://cloud.githubusercontent.com/assets/16568687/26501048/f64d686e-4255-11e7-833b-2338bdb4e856.PNG)

## snappy-ros
###  Travis 
![ros tri](https://cloud.githubusercontent.com/assets/16568687/26501567/9eaabb00-4257-11e7-8912-4bd35484221d.PNG)
### Coveralls
![tri-ros](https://cloud.githubusercontent.com/assets/16568687/26501571/9eb5268a-4257-11e7-8751-e7e4475ab6a1.PNG)
### David
![ros-dep](https://cloud.githubusercontent.com/assets/16568687/26501568/9eab1afa-4257-11e7-85c5-99db84ab8611.PNG)
![ros-dep2](https://cloud.githubusercontent.com/assets/16568687/26501569/9eb0b76c-4257-11e7-8f1b-3904b4e8bc72.PNG)
### Snyk vulnerabilities test
![ros-vul](https://cloud.githubusercontent.com/assets/16568687/26501570/9eb16068-4257-11e7-9b65-752f86e58fbf.PNG)

## ROS(Robotic Operating System) & Hardware Nodes
1. Publisher:Detailed info 
1.  Subscriber :Detailed info
1. Differential Drive:Detailed info
1. Quadrature encoder:Detailed info
1. Differential odometery :  Detailed info

Each of the nodes defined above can be used in a Node-RED applications.

Check out the following example of a Node-RED app that " Differential drive example gif/.img"


# Summary and Conclusions
 
The Snappy device is the Central System which as its own developed OS dumped in it,which have capability to interact and establish connection with different protocol devices,and providing a graphical programming language to program the hardware and control field devices.  The Software consists Nodes developed using node Red to configure the sensors, motor drivers etc which will implement Rapid Prototyping in Automation & Robotics.

Now hobbyist easily program hardware,it helps them create new projects avoiding necessity of learning new programming language or learning two different programming language for accomplish front end and backed design, programming through snappy application as drastically reduced development time for developers,engineers.Snappy made life easy by providing its features to power the projects you build. 

# References
## Appendix A: Individual Contributions

Adarsh Belavatagi

- mechanical Designing of enclosure for snappy circuit( Tordex apalis T30). 
- mechanical Designing of warehouse robot.   
- Programming snappy logic nodes and snappy io nodes
- helped in Enclosure assembly
- helped in Warehouse bot assembly

prajankya

- snappy-gui programming
- snappy-logic-nodes programming
- snappy-core programming
- snappy-io-nodes programming
- snappy-ros programming
- snappy-toradex programming
- Team management
- Gpio circuit designing
- Bot electrical designing
- Snappy product website
- helped in Enclosure assembly
- helped in Warehouse bot assembly

pradnya vs
- Velcro stitching 
- helped in Warehouse bot assembly



