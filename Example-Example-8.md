# **Example 8**

[0. Example 8](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-8/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-8#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Point Estimation Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-8#2-Prepare-for-Point-Estimation-Analysis)

[3. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-8#3-references)

# **0. Example 8**

This example has a linear limit state function in physical space as Eq. (1) [1].

![image-521](https://user-images.githubusercontent.com/53825204/220714359-45e0252d-a0ea-4fa7-a579-ed8a6f674c79.png)




Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-522](https://user-images.githubusercontent.com/53825204/220714425-98441ad6-3d98-4a06-aec5-da40f60638d8.png)


The probability density function for random variables is in accordance with Eq. (2).


![image-523](https://user-images.githubusercontent.com/53825204/220714594-be78f008-07b6-4b57-b817-5f8ae2656006.png)




# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-524](https://user-images.githubusercontent.com/53825204/220714631-093172cf-9db3-4cda-b5c2-89a58dc1a22c.png)


![image-525](https://user-images.githubusercontent.com/53825204/220714668-4d1fe135-aae7-47c8-bea6-f24ab0995559.png)

![image-526](https://user-images.githubusercontent.com/53825204/220714680-d12e8582-c93d-460f-a951-e3aa56431738.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-527](https://user-images.githubusercontent.com/53825204/220714757-cbb13109-0963-462a-b2a9-cf001dfc99a6.png)

![image-528](https://user-images.githubusercontent.com/53825204/220714764-6c7ff031-1f52-4fd7-8230-94ce78aa24b8.png)


# **2. Prepare for Point Estimation Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-529](https://user-images.githubusercontent.com/53825204/220714872-95f0cede-691b-4f0d-8344-49f8ed4d1dee.png)

![image-530](https://user-images.githubusercontent.com/53825204/220714882-0eb842dc-3955-45c7-a20d-20e908dc988b.png)



2.2 Generate Output object: Analysis > Output


![image-531](https://user-images.githubusercontent.com/53825204/220714967-af7fab60-4ea4-465f-82c9-76245cf41690.png)

![image-532](https://user-images.githubusercontent.com/53825204/220714983-458c8ed4-4b81-493f-8463-c405575d3e61.png)


2.3 Generate Point Estimation Analysis object: Analysis > Point Estimation Analysis


![image-533](https://user-images.githubusercontent.com/53825204/220715059-728e3e30-2d6e-4756-a67f-4ecc53f753ae.png)

![image-534](https://user-images.githubusercontent.com/53825204/220715066-14eca6ea-bdc7-484a-954e-9ac9db164cb6.png)


2.4 Run this Point Estimation Analysis object.


2.5 Show text result:

![image-535](https://user-images.githubusercontent.com/53825204/220715145-95e4ac9f-3004-4277-91c5-91e27b82e677.png)


# **3. References**

[1] Zhao YG, Ono T. Moment methods for structural reliability. Struct Saf 2001;23:47–75. https://doi.org/10.1016/S0167-4730(00)00027-8.