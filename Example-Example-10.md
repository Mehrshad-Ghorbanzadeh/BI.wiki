# **Example 10**

[0. Example 10](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-10/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-10#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Point Estimation Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-10#2-Prepare-for-Point-Estimation-Analysis)

[3. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-10#3-references)

# **0. Example 10**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-551](https://user-images.githubusercontent.com/53825204/220724320-b5f25ae0-0add-48f3-9411-a98bd5520831.png)





Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-552](https://user-images.githubusercontent.com/53825204/220724379-f4670642-39bc-474b-8429-5fff8fb486d9.png)




The probability density function for random variables is in accordance with Eq. (2).


![image-553](https://user-images.githubusercontent.com/53825204/220724419-827fb840-7a70-452a-a2e7-c16f925d5d67.png)


# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-554](https://user-images.githubusercontent.com/53825204/220724464-4b60516b-7371-46cf-bd10-48964ac3e75e.png)

![image-554](https://user-images.githubusercontent.com/53825204/220724487-2fa7f182-13f9-4c44-84ca-9dcb4ef922d9.png)

![image-556](https://user-images.githubusercontent.com/53825204/220724597-069090ea-3055-4e08-8700-721bea14ee75.png)

![image-557](https://user-images.githubusercontent.com/53825204/220724627-e296d63f-f782-4657-ae71-15736ed2ccab.png)

![image-558](https://user-images.githubusercontent.com/53825204/220724713-20bc9139-0256-45e0-b095-ecdf0a0d4047.png)

![image-559](https://user-images.githubusercontent.com/53825204/220724749-37fb531d-100d-4300-977e-1b46e795583d.png)

![image-560](https://user-images.githubusercontent.com/53825204/220724765-ad0c950d-35f0-4f9b-9ea2-98b080fc2cbb.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-561](https://user-images.githubusercontent.com/53825204/220724829-14b07e1c-6012-411d-bab4-97cf44afbb8e.png)

![image-562](https://user-images.githubusercontent.com/53825204/220724842-944eebc0-0420-4972-ae18-ae3754d63563.png)


# **2. Prepare for Point Estimation Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-563](https://user-images.githubusercontent.com/53825204/220724903-f0c3f5e4-0e89-4b2c-8206-faee05364d09.png)


![image-564](https://user-images.githubusercontent.com/53825204/220724965-6942dd10-2728-425f-8d64-7d7a04fe8252.png)


2.2 Generate Output object: Analysis > Output

![image-565](https://user-images.githubusercontent.com/53825204/220725191-df37e5da-14f6-48c7-b2b4-665b57cb3f76.png)


![image-566](https://user-images.githubusercontent.com/53825204/220725225-0a5f6aeb-f97e-498a-8968-329399742d59.png)


2.3 Generate Point Estimation Analysis object: Analysis > Point Estimation Analysis


![image-567](https://user-images.githubusercontent.com/53825204/220725256-5b3f6a1c-32c1-480c-9233-712154ed39dc.png)

![image-568](https://user-images.githubusercontent.com/53825204/220725277-8a570439-94d9-4f27-96b9-fae8fcd10c95.png)


2.4 Run this Point Estimation Analysis object.


2.5 Show text result:

![image-569-984x1024](https://user-images.githubusercontent.com/53825204/220725612-dece72e9-34bf-4799-9281-3e8ef994254f.png)


# **3. References**

[1] Zhao YG, Ono T. Moment methods for structural reliability. Struct Saf 2001;23:47–75. https://doi.org/10.1016/S0167-4730(00)00027-8.