
# Tool Name: MDOF (Multi-Degree of Freedom)

# Tool Audience(Users):

Students taking course in structural dynamics, earthquake or wind engineering.
Researchers/Practitioners trying to understand a building response

# Tool Purpose:

This educational application allows the user to explore the effects of different building parameters on the time history response of a building subjected to earthquake, wind or other loadings that generate a transient response of the structure, i.e. time varying response.

The building itself is represented by a shear building model: an idealization of a structure in which the mass is lumped at the floor levels and the beams are assumed infinitely stiff in flexure and axially inextensible, and the columns are axially inextensible.  The user inputs the floor weights and story properties (stiffness, yield strength, hardening ratio) of the stories, and a damping ratio for the elastic modes of vibration.  

The user can quickly explore the effect of changing weight, height, and stiffness on the tine history response. In addition nonlinear effects due to P-Delta  and soft story mechanisms can be studied. 

Earthquake Excitation:
For this input excitation the user can select from some existing ground accelerations or the user can add and select from their own motions. Internally the equations of motions are set up using the uniform excitation approach, i.e. MA + CV + KU = -MAg.  A consequence of this approach is that the floor displacements solved for are relative displacements. These equations are solved using the Newmark constant acceleration method and Newton-Raphson solution algorithm.

# Requirements:

A user group consisting of Professors teaching courses in dynamics, wind or earthquake engineering and graduate students who have previously taken such courses:  

SimCenter members:Prof. Steve Mahin, Dr. Frank McKenna
Non-SimCenter: Prof. Michael Scott (Oregon State Univeristy), Prof. Kevin Mackie (University of Central Florida)


The following are the main requirements identified. 

1.	User able to modify properties of building and see effect on response:
a.	Number of Floors
b.	Building Height and Weight
c.	Stiffness and Yield properties of Stories
d.	Floor Masses
e.	Optionally include PDelta effects
2.	User able to save current building properties into a file and subsequently load at any later instance in time.
3.	User able to view how response parameters change with time:
a.	Floor displacements and story shear forces.
4.	User able to subject building to earthquake response:
a.	User able to select from a range of ground motions stored as files on user system.
b.	User able to scale motion magnitude.
5.	User able to subject building to harmonic excitation:
a.	User able to vary magnitude and frequency of harmonic excitation
6.	User able to subject the building to wind loading
a.	Wind loads from file on user system.
7.	User able to select from various base isolation models to see effect of base isolation on response of building.
8.	User able to add floor and interstory damper systems to building to see effects of dampers on response of building.
9.	User able to able to view modal quantaties:
a.	Modal participation and modal mass
b.	Modal responses

Intended Users: Graduate Students/Researchers/Practicing Engineers.

Risks: 
Computational cost of coupling CFD to FEM if required may be computationally prohibitive for a tool looking to provide immediate feedback to user. Alternative provide Wind/Water loading as a set of prescribed floor loads that is read from a file.

Communications among team members while tool under development:
1.	Weekly meeting between Designer and Programmer while tool under active development.
2.	Weekly show and tell with other SimCenter programmers to elicit feedback while tool under active development.
3.	Before release of tool, provide tool to user group members for testing and feedback.

Staffing with Required Expertize:

Tool development requires user interface design, user interface programming, finite element programming for earthquake simulation and computational fluid dynamics for wind/water-structure coupling if necessary. 
          
	UI Design – Max Rutman.
              UI Programming/FE Programming – Frank McKenna.
              CFD Programming (if necessary) - Michael Motley, Peter McKenzie

Documentation:

This document and further documentation in form of short video documenting tool use and Verification examples available from tool website.

User Training/ Support:



#V&V:

Verification Examples:
1.	User can specify different properties and check fundamental period of structure. Results for a few specific examples from textbooks: 
a.	Example 10.1, [PAZ]: with w1=52.5k, w2=25.5k, K1=30.7k/in; k2=44.3k/in  T1 = 0.532sec.
b.	
2.	User can make changes to default building. Save changes. Restart and load previously saved building.
3.	User can specify different parameters while viewing displacement and shear force diagrams to see the change in response when new parameters are input.
4.	Earthquake: Using ‘Dynamic of Structures’ by A.K.Chopra
a.	Compare to results of 3 linear SDOF models in section 6.4 (fig 6.4.1)
b.	Compare to results of 3 nonlinear SDOF models in section 7.4 (fig 7.4.3)
c.	Compare to results of linear MDOF model in Example 13.2.
5.	Using Matlab source code, compare with results of above
6.	Compare with results of same Matlab for nonlinear MDOF subject to el Centro. 


#Implementation on DesignSafe-ci.

The tool is built as a stand alone desktop application. It is made avai
