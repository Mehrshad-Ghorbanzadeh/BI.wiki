# **Example 12**

[0. Example 12](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-12/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-12#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Point Estimation Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-12#2-Prepare-for-Point-Estimation-Analysis)

[3. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-12#3-references)

# **0. Example 12**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-584](https://user-images.githubusercontent.com/53825204/220732106-b620216a-147b-42a9-93b3-bc195414a5f6.png)




Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-585](https://user-images.githubusercontent.com/53825204/220732147-8048466b-dc1f-4cfa-a60d-2b0b60991830.png)





The probability density function for random variables is in accordance with Eq. (2).


![image-586](https://user-images.githubusercontent.com/53825204/220732187-9bc44277-450a-4825-9e67-9b1e0ac40ab1.png)




# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-586](https://user-images.githubusercontent.com/53825204/220732221-1e711041-ea10-49d6-9e9a-a864be5c964d.png)


![image-587](https://user-images.githubusercontent.com/53825204/220732253-1fcfe254-4876-4d79-b4e5-b90c66e979e2.png)



1.2 Generate Correlation Coefficient object: Define > Correlation

![image-588](https://user-images.githubusercontent.com/53825204/220732309-9f60bb6d-cc51-44bd-8d1a-aeb3c22b7b9e.png)


![image-589](https://user-images.githubusercontent.com/53825204/220732319-9a46e97e-d066-4337-aae6-93b978a8e123.png)



# **2. Prepare for Point Estimation Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer


![image-590](https://user-images.githubusercontent.com/53825204/220732369-809195a9-bbba-4437-8364-711ff836f6bd.png)


![image-591](https://user-images.githubusercontent.com/53825204/220732387-43e908b9-d421-4263-8c9e-57bfb5efcf04.png)


2.2 Generate Output object: Analysis > Output

![image-592](https://user-images.githubusercontent.com/53825204/220732431-9a59c78c-c4a2-4fff-9e97-21db6cec963a.png)


![image-593](https://user-images.githubusercontent.com/53825204/220732441-71e81368-dfa4-43c0-b51c-8cc2e5ff09eb.png)



2.3 Generate Point Estimation Analysis object: Analysis > Point Estimation Analysis



![image-594](https://user-images.githubusercontent.com/53825204/220732513-463d4dc0-c05b-45f1-84d3-4197a52a3bc8.png)


![image-595](https://user-images.githubusercontent.com/53825204/220732522-e204430c-fef9-47b5-a9dd-a6befaf9b30c.png)



2.4 Run this Point Estimation Analysis object.


2.5 Show text result:


![image-596](https://user-images.githubusercontent.com/53825204/220732571-646e0a9b-339f-47c6-90c2-c5a9747dde5a.png)


# **3. References**

[1] Zhao Y-G, Ono T. New Point Estimates for Probability Moments. J Eng Mech 2000;126:433–6. https://doi.org/10.1061/(asce)0733-9399(2000)126:4(433).