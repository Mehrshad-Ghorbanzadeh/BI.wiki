# **Example 13**

[0. Example 12](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-13/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-13#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Point Estimation Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-13#2-Prepare-for-Point-Estimation-Analysis)

[3. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-13#3-references)

# **0. Example 13**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-401](https://user-images.githubusercontent.com/53825204/220836450-dd33c96c-31b9-42b3-bf9e-f1821800dd98.png)



Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-585](https://user-images.githubusercontent.com/53825204/220836467-f65db421-f0d3-491f-b082-6c58d6f335da.png)




The probability density function for random variables is in accordance with Eq. (2).


![image-586](https://user-images.githubusercontent.com/53825204/220836490-1d8cc736-d612-4ebb-be55-67e40e40cd29.png)





# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-587](https://user-images.githubusercontent.com/53825204/220836525-76e6633b-ac74-42ac-9e5d-1a1b3e7e1211.png)

![image-588](https://user-images.githubusercontent.com/53825204/220836545-81d83c3d-d26c-49ac-9bb7-85f9db87560b.png)

![image-589](https://user-images.githubusercontent.com/53825204/220836560-2b28c9e6-082f-4d08-9485-d14c4bc71f0c.png)

![image-590](https://user-images.githubusercontent.com/53825204/220836581-41f410e3-0a07-4b95-86c7-8f839f121556.png)



1.2 Generate Correlation Coefficient object: Define > Correlation

![image-591](https://user-images.githubusercontent.com/53825204/220836598-f8b6d3ca-9c3e-4f78-af20-e6de7ed3aa53.png)


![image-592](https://user-images.githubusercontent.com/53825204/220836604-096d6deb-1c98-4529-a2cf-ba3c7f8b3958.png)



# **2. Prepare for Point Estimation Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-593](https://user-images.githubusercontent.com/53825204/220836629-87829cfa-7a11-4646-bad4-73dfce9846a8.png)


![image-594](https://user-images.githubusercontent.com/53825204/220836636-cc3de37e-fb47-4ddf-947f-3409694a0f2b.png)

2.2 Generate Output object: Analysis > Output

![image-595](https://user-images.githubusercontent.com/53825204/220836668-e4e14edc-0dd4-4cc8-b8f4-57267f4bcd5d.png)

![image-596](https://user-images.githubusercontent.com/53825204/220836675-97933e61-3f2c-45c3-a3f1-c3020da925ef.png)



2.3 Generate Point Estimation Analysis object: Analysis > Point Estimation Analysis

![image-597](https://user-images.githubusercontent.com/53825204/220836703-215b2fcc-3b7d-4ce8-ae42-b05a133c5f57.png)

![image-598](https://user-images.githubusercontent.com/53825204/220836710-8f9cf6cf-8117-47e3-93e4-b6e669c0e14f.png)



2.4 Run this Point Estimation Analysis object.


2.5 Show text result:


![image-599-1024x721](https://user-images.githubusercontent.com/53825204/220836732-3c46b8d5-18df-4252-9584-18b9341af06e.png)




# **3. References**

[1] Zhao Y-G, Ono T. New Point Estimates for Probability Moments. J Eng Mech 2000;126:433–6. https://doi.org/10.1061/(asce)0733-9399(2000)126:4(433).