# Welcome to the sky130-pv-workshop wiki!
# Lab 1 
### L1 tools installation
![image](https://user-images.githubusercontent.com/12151062/194948584-bf9c66df-baee-4a6d-9e5b-0aed267abc7a.png)
### L2-L3 Creating simple schematic with xschem
![image](https://user-images.githubusercontent.com/12151062/194958946-b8caeea8-73d6-4b94-a17d-c1790f8b1d02.png)
L4 Creating the symbol ; testbench schematic and simulation without parasitics
![image](https://user-images.githubusercontent.com/12151062/194962573-c99d420e-ece5-4c9f-857e-7b2c75803624.png)
### L5 Importing schematic to Layout and Inverter layout
![image](https://user-images.githubusercontent.com/12151062/194970565-9be07088-1d24-493f-9474-d896ffcff752.png)
![image](https://user-images.githubusercontent.com/12151062/194970986-9aa4e9d0-f3dd-4015-8361-aabe643c9fc1.png)
### L6 post layout simulation
![image](https://user-images.githubusercontent.com/12151062/194972511-6209bb69-ebcb-49b5-8e91-d22954c19e12.png)

# lab2
## L1 GDS Read
Let start  with magic setup
```
michel.agoyan@pv-workshop-05:~$ mkdir lab2
michel.agoyan@pv-workshop-05:~$ cd lab2
michel.agoyan@pv-workshop-05:~/lab2$ mkdir mag
michel.agoyan@pv-workshop-05:~/lab2$ cp /usr/share/pdk/sky130A/libs.tech/magic/sky130A.magicrc  .magicrc
michel.agoyan@pv-workshop-05:~/lab2$ magic -d XR
```
exploring style

From the tcl console of magic :
```
Main console display active (Tcl8.6.8 / Tk8.6.8)
% cif listall istyle
sky130(vendor) sky130() rdlimport
% cif list istyle
sky130(vendor)
% cif istyle  sky130()
Input style sky130(): scaleFactor=2, multiplier=2
CIF input style is now "sky130()"
% cif list istyle
sky130()
% gds read /usr/share/pdk/sky130A/libs.ref/sky130_fd_sc_hd/gds/sky130_fd_sc_hd.gds
```
Since the style use for sky130 is not the vendor one pin nameq appear as text instead of label
![image](https://user-images.githubusercontent.com/12151062/195438742-aa59b337-1255-4620-9f5d-cd348eea2b5d.png)

Select the vendor style. Pin names appear now as port labels
```
% cif istyle  sky130(vendor)
Input style sky130(vendor): scaleFactor=2, multiplier=2
CIF input style is now "sky130(vendor)"
% gds read /usr/share/pdk/sky130A/libs.ref/sky130_fd_sc_hd/gds/sky130_fd_sc_hd.gds
```
![image](https://user-images.githubusercontent.com/12151062/195440276-6611639a-abe6-45fa-a1e8-52e8c744ee6d.png)
```
% gds noduplicates 
0
% gds noduplicates true
% cif istyle  sky130(vendor)
Input style sky130(vendor): scaleFactor=2, multiplier=2
CIF input style is now "sky130(vendor)"
```
![image](https://user-images.githubusercontent.com/12151062/195442417-3dc480ea-fb43-4120-97f6-635107f323cf.png)

## L2 ports
gds misses metadata such as port class, port use  , never the port index order are preserve
```
Reading "sky130_fd_sc_hd__and2b_1".
Warning:  cell sky130_fd_sc_hd__and2b_1 already existed before reading GDS!
% 
% port index
3
% port index
Exactly one label may be present under the cursor box.
Use "port <name> ..." to specify a uniqe port.
% port index
Exactly one label may be present under the cursor box.
Use "port <name> ..." to specify a uniqe port.
% port first
1
% port 1 name
VPWR
% port 1 class
default
% port 1 use
default
% 
```

![image](https://user-images.githubusercontent.com/12151062/195449502-e596cafe-dde7-49b5-974b-2e0cbeb265d5.png)

## L3 abstract views
Reading the lef file and loading nand2_1.
We can see what exactly is an abstract view, we don't find transistors it's main purpose is for place and route.
We can also see using commands port  name , class  and use  that abstract view embed metadata
![image](https://user-images.githubusercontent.com/12151062/195450990-86b56a63-16a2-4505-9d99-09ccb7f20a8d.png)
But it doesn't not contain any information about pin order. Reading the ngspice netlist corresponding to the stdcells solve this issue:
```
% readspice /usr/share/pdk/sky130A/libs.ref/sky130_fd_sc_hd/spice/sky130_fd_sc_hd.spice
```
![image](https://user-images.githubusercontent.com/12151062/195453474-fdcb6b46-5c9f-4173-b66a-0299b5e6fb7c.png)
Trying to figure out the difference between abstract view and gds , we load the and2_1 lef file and save it as a gds file
![image](https://user-images.githubusercontent.com/12151062/195454782-22f333a2-7a6d-4a4f-adc7-9e5320514403.png)
Reading back the gds file we've just save we see things go wrong because Magic is not suppose to do that.
Lef files know about two kinds of metal pins and obstructions.
![image](https://user-images.githubusercontent.com/12151062/195456180-a4d3d2fe-84f0-455b-b778-961a10899bb3.png)

```
%property
{LEFclass CORE} {LEFsite unithd} {FIXED_BBOX 0 0 460 544} {GDS_FILE $PDKPATH/libs.ref/sky130_fd_sc_hd/gds/sky130_fd_sc_hd.gds} {GDS_START 336980} {GDS_END 341822} {LEFsymmetry X Y R90} {path 0.000 13.600 11.500 13.600 }
```
‌
![image](https://user-images.githubusercontent.com/12151062/195459260-7081a332-3d46-4365-a84a-95be58265451.png)
![image](https://user-images.githubusercontent.com/12151062/195459530-836fa015-9c85-42d2-a080-06327d66d16b.png)

Reading gds and2_1 vendor file and examining property 
```
% gds readonly true
% gds rescale false
% gds read /usr/share/pdk/sky130A/libs.ref/sky130_fd_sc_hd/gds/sky130_fd_sc_hd.gds% load sky130_fd_sc_hd__and2_1
% load sky130_fd_sc_hd__and2_1
% property
{FIXED_BBOX 0 0 460 544} {GDS_FILE $PDKPATH/libs.ref/sky130_fd_sc_hd/gds/sky130_fd_sc_hd.gds} {GDS_END 341822} {GDS_START 336980} {path 0.000 13.600 11.500 13.600 }
% 
```
## L4 Basic extraction
```
%load sky130_fd_sc_hd__and2_1
% extract all
Extracting sky130_fd_sc_hd__and2_1 into sky130_fd_sc_hd__and2_1.ext:
% ext2spice lvs
% ext2spice
exttospice finished.
```
The resulting spice netlist :
```
* NGSPICE file created from sky130_fd_sc_hd__and2_1.ext - technology: sky130A

.subckt sky130_fd_sc_hd__and2_1 A B VGND VNB VPB VPWR X
X0 VPWR B a_59_75# VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X1 X a_59_75# VPWR VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=1e+06u l=150000u
X2 VGND B a_145_75# VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X3 a_59_75# A VPWR VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X4 X a_59_75# VGND VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=650000u l=150000u
X5 a_145_75# A a_59_75# VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
```
Extracting parasitic capacitors
```
% ext2spice cthresh 0
% ext2spice
exttospice finished
```
At the end of the spice netlist we can see the extracted parasitic capacitors
```
* NGSPICE file created from sky130_fd_sc_hd__and2_1.ext - technology: sky130A

.subckt sky130_fd_sc_hd__and2_1 A B VGND VNB VPB VPWR X
X0 VPWR B a_59_75# VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X1 X a_59_75# VPWR VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=1e+06u l=150000u
X2 VGND B a_145_75# VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X3 a_59_75# A VPWR VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X4 X a_59_75# VGND VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=650000u l=150000u
X5 a_145_75# A a_59_75# VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
C0 X B 0.01fF
C1 VGND A 0.02fF
C2 X a_59_75# 0.21fF
C3 B VPWR 0.01fF
C4 B A 0.15fF
C5 VPWR a_59_75# 0.36fF
C6 a_59_75# A 0.19fF
C7 B VPB 0.00fF
C8 VPB a_59_75# 0.00fF
C9 X VPWR 0.22fF
C10 X A 0.01fF
C11 B VGND 0.01fF
C12 VPWR A 0.03fF
C13 X VPB 0.00fF
C14 a_59_75# VGND 0.20fF
C15 VPB VPWR 0.03fF
```
Some of them  have 0F value, we can filter them out by choosing a threshold
```
% ext2spice cthresh 0.01
% ext2spice
exttospice finished
```
```
* NGSPICE file created from sky130_fd_sc_hd__and2_1.ext - technology: sky130A


.subckt sky130_fd_sc_hd__and2_1 A B VGND VNB VPB VPWR X
X0 VPWR B a_59_75# VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X1 X a_59_75# VPWR VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=1e+06u l=150000u
X2 VGND B a_145_75# VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X3 a_59_75# A VPWR VPB sky130_fd_pr__pfet_01v8_hvt ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
X4 X a_59_75# VGND VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=650000u l=150000u
X5 a_145_75# A a_59_75# VNB sky130_fd_pr__nfet_01v8 ad=0p pd=0u as=0p ps=0u w=420000u l=150000u
C0 a_59_75# A 0.19fF
C1 X A 0.01fF
C2 VGND a_59_75# 0.20fF
C3 VGND X 0.18fF
C4 a_59_75# a_145_75# 0.02fF
C5 VGND A 0.02fF
C6 VPWR VPB 0.03fF
C7 a_59_75# B 0.30fF
C8 B X 0.01fF
C9 VPWR a_59_75# 0.36fF
C10 VPWR X 0.22fF
C11 B A 0.15fF
C12 VGND B 0.01fF
C13 VPWR A 0.03fF
C14 VGND VPWR 0.01fF
C15 a_59_75# X 0.21fF
```
# Lab3
## L1-2 width and Spacing rules
### Exercice 1a
 * Place the cursor on the shape and  then type 's' to select it and '?'  to see the report of DRC on this shapet. Here the minimum width of m2 is violated. The commands use to fix the error appear in the tkcon  
![image](https://user-images.githubusercontent.com/12151062/195882939-511d324c-9997-4316-9356-98c9620dedba.png)
### Exercice 1b
*  To fix the DRC error (here pacing violation) we move the shape we select it and use the right arrow of the numpad (key 6).
Is it possible also to use the move command. We notice that  the DRC error counter decreases by 2 when we fix the error. this because the spacing error is reported twice this a symmetric  spacing error(on each shape)

Rem : to select the part of a shape inside the selected area type 'a'

![image](https://user-images.githubusercontent.com/12151062/195886741-8faac2a8-bbec-4c6c-9ef8-38b7828508b5.png)
### Exercice 1c
*  Here the spacing error is not symmetric we solve it by moving the small shape on the rigth
![image](https://user-images.githubusercontent.com/12151062/195891114-fffef10a-3114-4cf0-b5b6-497fa78e86e9.png)
### Exercice 1d
 * Here we have  to stretch the shape to git rid of the notch rule error. We use 'shift' and the 'up' key of the numpad.
![image](https://user-images.githubusercontent.com/12151062/195893700-4c8416cd-e545-4ce7-81dc-7fa8044143c2.png)
## L3  Vias
![image](https://user-images.githubusercontent.com/12151062/195925367-26147d5e-7ee9-42da-9370-68a35e316bbc.png)
* Via overlap
![image](https://user-images.githubusercontent.com/12151062/195938640-1b137657-fd21-4100-b272-fda1de462e02.png)
* auto generate via  : shift + left mouse button = via to the upper layer   shift+ right mouse button = via to the under layer
![image](https://user-images.githubusercontent.com/12151062/195935243-d8671c7f-2424-4b86-9c9f-2445253f934b.png)
minimum Area and minimum hole rules
![image](https://user-images.githubusercontent.com/12151062/195943418-5095c978-7d12-4230-ae00-8137a51de572.png)
