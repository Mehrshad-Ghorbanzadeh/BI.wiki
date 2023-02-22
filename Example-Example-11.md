# **Example 11**

[0. Example 11](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-11/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-11#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Point Estimation Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-11#2-Prepare-for-Point-Estimation-Analysis)

[3. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-11#3-references)

# **0. Example 11**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-570](https://user-images.githubusercontent.com/53825204/220726770-ecba8101-f919-4e97-990e-dce0498ec731.png)




Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.



![image-571](https://user-images.githubusercontent.com/53825204/220726892-863a52f1-ac6f-46a4-a8fe-e2e6094544f7.png)



The probability density function for random variables is in accordance with Eq. (2).


![image-572](https://user-images.githubusercontent.com/53825204/220727167-8b92b162-1790-4952-8aa6-4f4f58ae97b5.png)



# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-573](https://user-images.githubusercontent.com/53825204/220727439-0a0bc10e-2a32-479e-bfd6-51992fd2b1af.png)


![image-574](https://user-images.githubusercontent.com/53825204/220727505-1b8cfb51-c2e8-4e10-9e26-40edf930c1ba.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-575](https://user-images.githubusercontent.com/53825204/220727861-85e8550f-14e2-428f-8b78-3e37fae787c0.png)


![image-576](https://user-images.githubusercontent.com/53825204/220727925-be437e13-5ea2-4a3a-887f-4a92fefbfde7.png)


# **2. Prepare for Point Estimation Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-577](https://user-images.githubusercontent.com/53825204/220728146-8b3ad212-e836-439b-b5cc-bea68e5343cd.png)


![image-578](https://user-images.githubusercontent.com/53825204/220728166-e30d2db2-176a-4894-baee-8dcd77e05c8c.png)



2.2 Generate Output object: Analysis > Output


![image-579](https://user-images.githubusercontent.com/53825204/220728256-fae4c395-155f-465c-bc4e-de5ed4bfbce2.png)

![image-580](https://user-images.githubusercontent.com/53825204/220728262-c8ae5f12-5be6-49b2-8447-da6629955d06.png)



2.3 Generate Point Estimation Analysis object: Analysis > Point Estimation Analysis


![image-581](https://user-images.githubusercontent.com/53825204/220728327-edc16a3b-7918-4916-84eb-fe9fa485cdb9.png)

![image-582](https://user-images.githubusercontent.com/53825204/220728338-320ac6f4-0a3b-47bb-9d6c-46a2eec3ae43.png)



2.4 Run this Point Estimation Analysis object.


2.5 Show text result:

![image-583](https://user-images.githubusercontent.com/53825204/220728396-c91735ff-636d-4f53-8fa6-0181adb027c9.png)



# **3. References**

[1] Zhao Y-G, Ono T. New Point Estimates for Probability Moments. J Eng Mech 2000;126:433–6. https://doi.org/10.1061/(asce)0733-9399(2000)126:4(433).