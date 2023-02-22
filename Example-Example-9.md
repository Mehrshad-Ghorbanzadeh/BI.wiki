# **Example 9**

[0. Example 9](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-9/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-9#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Point Estimation Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-9#2-Prepare-for-Point-Estimation-Analysis)

[3. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-9#3-references)

# **0. Example 9**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-536](https://user-images.githubusercontent.com/53825204/220717913-93e9cac6-fec0-4846-afab-02928aaab3a8.png)




Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-537](https://user-images.githubusercontent.com/53825204/220718143-2d59dfa8-1e12-4aae-b6c5-def6e6be4418.png)



The probability density function for random variables is in accordance with Eq. (2).


![image-538](https://user-images.githubusercontent.com/53825204/220718022-7c6c6cd3-af5e-45b6-839d-647e443824ae.png)





# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable



![image-539](https://user-images.githubusercontent.com/53825204/220718303-86ea00d6-ef3b-460e-a01b-60aa66ec34a4.png)

![image-540](https://user-images.githubusercontent.com/53825204/220719231-e4393e03-b255-4d0e-83c0-bf51e67f296c.png)

![image-541](https://user-images.githubusercontent.com/53825204/220719253-f0d51b3e-e6ba-4832-a4c4-5a0f728e6a17.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-542](https://user-images.githubusercontent.com/53825204/220718499-12ff9ad0-7a4c-4814-9322-a9829f12ecb2.png)

![image-543](https://user-images.githubusercontent.com/53825204/220718510-aca67830-cee3-4b8c-9bf1-106d74096860.png)


# **2. Prepare for Point Estimation Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer








2.2 Generate Output object: Analysis > Output





2.3 Generate Point Estimation Analysis object: Analysis > Point Estimation Analysis





2.4 Run this Point Estimation Analysis object.


2.5 Show text result:




# **3. References**

[1] Zhao YG, Ono T. Moment methods for structural reliability. Struct Saf 2001;23:47–75. https://doi.org/10.1016/S0167-4730(00)00027-8.