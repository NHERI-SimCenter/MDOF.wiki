
# About
The educational Multi-Degree of Freedom, MDOF, application allows the students to explore the effects of different building parameters and forcing function on the time history response of a building.  

The building is represented by a shear building model: an idealization of a structure in which the mass is lumped at the floor levels and the beams are assumed infinitely stiff in flexure and axially inextensible, and the columns are axially inextensible.  The user inputs the floor weights and story properties (stiffness, yield strength, hardening ratio) of the stories, and a damping ratio for the structure. The user selects from a series of included input forcing functions

The user can quickly explore the effect of changing weight, height, and stiffness on the tine history response. In addition nonlinear effects due to P-Delta  and soft story mechanisms can be studied. 

## Earthquake - Uniform Excitation
For this forcing function the user selects from a set of predefined or user provided ground accelerations. The equations of motions are set up using the uniform excitation approach, i.e. MA + CV + KU = -MAg. These equations are solved using the Newmark constant acceleration method and Newton-Raphson solution algorithm. 

NOTE: A consequence of this approach is that the floor displacements solved for are relative displacements. 

