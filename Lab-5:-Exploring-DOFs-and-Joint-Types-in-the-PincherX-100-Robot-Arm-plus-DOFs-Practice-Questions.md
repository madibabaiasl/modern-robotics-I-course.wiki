## Objectives of lab 5

- Understanding the concept of DOFs and different joint types using the PincherX 100 Robot Arm
- Being able to calculate the DOFs for different types of robots and mechanisms

## PincherX 100 Robot Arm DOFs and Joint Types

**Equipment:**

- PincherX 100 Robot Arm
- Computer with PincherX control software installed

**Step 1.** Identify the joint types in the PincherX 100 robot arm and discuss how they constrain the movement of the links.

**Step 2.** Using Grübler’s formula that we learned in lesson 2, calculate the total DOFs of the PincherX 100 Robot Arm (do not take into account the opening and closing of the end-effector). Note that a joint connects two links and traditionally ground is considered a link (because the first joint connects the ground to the first link of the robot). 

**Step 3.** Using the joint control code in Lab 4, experimentally show that the robot actually has that number of DOFs. Write the code and first show it in simulation and then try it on the robot arm. 

Answer for me: m = 6, N = 5, J = 4, sigma_f_i = 4 --> dof = 4 dofs

## Practice Exercises

1. Three identical SRS open-chain arms are grasping a common object, as shown in the figure below:

<figure>
<p align="center">
<img width="465" alt="SRS arms grasping a common object" src="https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/7462e269-1945-4462-bf23-85136c41bb0c">
<figcaption> <p align="center">Three cooperating SRS arms grasping a common object. Exercise is from the Modern Robotics book by Frank Park and Kevin Lynch. </figcaption></p>
</p>
</figure>


Find the number of degrees of freedom of this system using Grubler's formula. Verify that it actually has that many DOFs. 

2. Write a Python program that gets the number of degrees of freedom of a single body (m), number of bodies (N), number of joints (J), and number of joints with 1, 2, and 3 DOFs as inputs from the user and prints out the number of degrees of freedom of that mechanism. Numerically, verify that your program works using the above examples. **Useful hint:** If you needed to change a string to an integer, do so using the int() function. 

## Guidelines for Lab 5 report

- Submit one report per group. Note that each member of the group should have an equal contribution to documenting and writing the report (as always be an ethical engineer and disclose all your collaborators including the AI ones).
- The reports should follow the same template as Lab 1.
- The codes that you wrote should be uploaded to your GitHub repo for this course (you can make a folder and call it Lab 5). 
- Use a lot of descriptive figures when possible.
- Submit one 1-3 minute video that shows that your robot is actually doing what it is supposed to do (steps above). The video should start with you introducing yourself and then showcasing how your implementation of the lab on the robot actually works. 
- Reports are due one week after the class that they completed. You can submit the report one week later than the due date for half credit.

Pat yourself on the back for completing Lab 2! You've done a fantastic job.