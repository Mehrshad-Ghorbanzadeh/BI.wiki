# **Example 2**

[0. Example 2](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#2-prepare-for-form-analysis)

[3. Prepare for SORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#3-prepare-for-sorm-analysis)

[4. Prepare for FOTM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#4-prepare-for-fotm-analysis)

[5. Prepare for Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#5-prepare-for-sampling-analysis)

[6. Prepare for Histogram Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#6-prepare-for-histogram-sampling-analysis)

[7. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#7-prepare-for-optimization-analysis)

[8. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#8-references)

# **0. Example 2**

This example has a linear limit state function in physical space as Eq. (1) [1,2].


![image-185](https://user-images.githubusercontent.com/53825204/220631999-19108e94-9c92-4c30-8782-472706bf1bb0.png)


Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.

![image-186](https://user-images.githubusercontent.com/53825204/220632095-01ea940a-a0d3-4fe0-a2cf-a51e68c8343d.png)


The probability density function for random variables is in accordance with Eq. (2).

![image-187](https://user-images.githubusercontent.com/53825204/220632155-c74f745f-f391-4c43-9ec7-bb3b4870669a.png)


# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-188](https://user-images.githubusercontent.com/53825204/220632265-782bb9d5-2faf-4b8a-b63e-0acb2958a492.png)

![image-189](https://user-images.githubusercontent.com/53825204/220632559-5d5d5ac9-b603-413d-82ac-787f8c29cb1a.png)

![image-190](https://user-images.githubusercontent.com/53825204/220632572-12e03ac2-1436-454e-9b6d-ef661b725f9e.


![image-191](https://user-images.githubusercontent.com/53825204/220632899-7d4c88c5-eaa4-47a0-acbf-3fe878832813.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-192](https://user-images.githubusercontent.com/53825204/220633008-5146523e-b1b7-48d7-a33f-d1f95ea48f21.png)

![image-193](https://user-images.githubusercontent.com/53825204/220633026-1141124b-d0c1-40cc-aca9-3ead882b2978.png)

![image-194](https://user-images.githubusercontent.com/53825204/220633043-c7cbd191-ef85-4459-82b9-be21ffa466b2.png)

![image-195](https://user-images.githubusercontent.com/53825204/220633057-24dbc1fa-c76c-4bb1-8c57-2bf7719c75f5.png)


1.3 Generate Limit State Function object: Define > Limit State Function

![image-196](https://user-images.githubusercontent.com/53825204/220633414-7790b014-5145-4a8f-a8ab-6cadad1c5e10.png)

![image-197](https://user-images.githubusercontent.com/53825204/220633450-2a850bf8-3b10-4bc0-8bc4-c7aea8587672.png)


# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-198](https://user-images.githubusercontent.com/53825204/220633484-101ba22c-829a-462e-ab09-d8264a664c47.png)


![image-199](https://user-images.githubusercontent.com/53825204/220633497-9105b773-8bce-4fa1-b2b3-26c62ad76fb3.png)


2.2 Generate Convergence Checker object: Analysis > Convergence Checker





2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher




2.4 Generate Merit Checker object: Analysis > Merit Checker




2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.




2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.




2.7 Generate Output object: Analysis > Output




2.8 Generate FORM Analysis object: Analysis > FORM Analysis




2.9 Run this FORM Analysis object.

2.10 Show Plot result:




2.11 Show text result:




# **3. Prepare for SORM Analysis**

3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output




3.3 Generate SORM Analysis object: Analysis > SORM Analysis





3.4 Run this SORM Analysis object.

3.5 Plot result is the same as FORM Analysis

3.6 Show text result: (After FORM Analysis results, there is the SORM Analysis result.)




# **4. Prepare for FOTM Analysis**


4.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

4.2 Generate Output object: Analysis > Output



4.3 Generate FOTM Analysis object: Analysis > FOTM Analysis




4.4 Run this FOTM Analysis object.

4.5 Show Plot result:



4.6 Show text result:




# **5. Prepare for Sampling Analysis**


5.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

5.2 Generate Random Number Generator object: Analysis > Random Number Gen




5.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator



5.4 Generate Output object: Analysis > Output




5.5 Generate Sampling Analysis object: Analysis > Sampling Analysis




5.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

5.7 Show Plot result:




5.8 Show text result:




# **6. Prepare for Histogram Sampling Analysis**


6.1 Generate Limit State Function object: Define > Limit State Function

Remove “18” from the first limit state function in Eq. (1).




6.2 Generate Random Number Generator object: Analysis > Random Number Gen




6.3 Generate Accumulator (Histogram) object: Analysis > Accumulator






6.4 Generate Output object: Analysis > Output




6.5 Generate Histogram Sampling Analysis object: Analysis > Hist Sampling Analysis





6.6 Run this Histogram Sampling Analysis object.

6.7 Show Plot result:



6.8 Show text result:



6.9 To determine the probability of failure, using the CDF diagram in the plot, the CDF value is read at 18, which is equal to 0.996972. Given that the negative sign was omitted from the limit state function, the value of the probability of failure is now obtained: using Eq. (3).




The reliability index for this failure probability is determined from Eq. (4).




# **7. Prepare for Optimization Analysis**


7.1 Generate Output object: Analysis > Output





7.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method






SLSQP Method






COBYLA Method





7.3 Run this Optimization object.

7.4 Show the Plot and Text result of each method:

TRSQP Method




SLSQP Method





COBYLA Method



# **8. References**

[1] Piric K. Reliability analysis method based on determination of the performance function’s PDF using the univariate dimension reduction method. Struct Saf 2015;57:18–25. https://doi.org/10.1016/j.strusafe.2015.07.005.

[2] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.