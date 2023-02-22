# **Example 6**

[0. Example 6](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#2-prepare-for-form-analysis)

[3. Prepare for FOTM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#3-prepare-for-fotm-analysis)

[4. Prepare for Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#4-prepare-for-sampling-analysis)

[5. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#5-prepare-for-optimization-analysis)

[6. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#6-references)

# **0. Example 6**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-450](https://user-images.githubusercontent.com/53825204/220704547-5cad1442-504b-433a-a086-cb5ae52e490a.png)




Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-451](https://user-images.githubusercontent.com/53825204/220704627-2463e0ce-f898-445b-94d9-bc7e2e8fe7c7.png)



The probability density function for random variables is in accordance with Eq. (2) and Eq. (3).


![image-452](https://user-images.githubusercontent.com/53825204/220704679-15af36fd-7709-4c7f-afa5-8886baffa5be.png)


# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-453](https://user-images.githubusercontent.com/53825204/220704736-19c9c554-7355-48dc-9ac6-bd6f2ff0ce3b.png)

![image-454](https://user-images.githubusercontent.com/53825204/220704780-a0bf5650-0099-4430-b500-b154d728933d.png)

![image-455](https://user-images.githubusercontent.com/53825204/220704809-ed8fae0b-8637-47f7-b32f-82d5469d4dda.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-456](https://user-images.githubusercontent.com/53825204/220704879-3995f521-6c86-4425-ad5e-74f079767425.png)


![image-457](https://user-images.githubusercontent.com/53825204/220704887-3d0a89f8-a1e1-49e6-b7ea-156a227de811.png)

1.3 Generate Limit State Function object: Define > Limit State Function


![image-458](https://user-images.githubusercontent.com/53825204/220705790-63e969f8-aad0-4bde-b3ce-b5527e806f6b.png)


![image-459](https://user-images.githubusercontent.com/53825204/220705010-e8d5308e-0f52-4248-86ab-3e99dd2fa48a.png)


# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer



![image-461](https://user-images.githubusercontent.com/53825204/220705269-775f3ef2-401a-425b-9335-db8d36631a80.png)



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




# **3. Prepare for FOTM Analysis**


3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output







3.3 Generate FOTM Analysis object: Analysis > FOTM Analysis





3.4 Run this FOTM Analysis object.

3.5 Show Plot result:




3.6 Show text result:







# **4. Prepare for Sampling Analysis**


4.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

4.2 Generate Random Number Generator object: Analysis > Random Number Gen





4.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator




4.4 Generate Output object: Analysis > Output




4.5 Generate Sampling Analysis object: Analysis > Sampling Analysis





4.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

4.7 Show Plot result:







4.8 Show text result:





# **5. Prepare for Optimization Analysis**


5.1 Generate Output object: Analysis > Output





5.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method





SLSQP Method




COBYLA Method





5.3 Run this Optimization object.

5.4 Show the Plot and Text result of each method:

TRSQP Method







SLSQP Method








COBYLA Method







# **6. References**

[1] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.