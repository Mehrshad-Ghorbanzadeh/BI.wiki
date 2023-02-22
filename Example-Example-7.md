# **Example 7**

[0. Example 7](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-7/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-7#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Point Estimation Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-7#2-Prepare-for-Point-Estimation-Analysis)

[3. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-7#3-references)

# **0. Example 7**

This example has a linear limit state function in physical space as Eq. (1) [1].

![image-504](https://user-images.githubusercontent.com/53825204/220709246-16b18278-4244-4391-a137-df8ccbccd836.png)



Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-505](https://user-images.githubusercontent.com/53825204/220709327-a121b1e1-1915-4160-9adb-6de18fbe43f6.png)




The probability density function for random variables is in accordance with Eq. (2).


![image-506](https://user-images.githubusercontent.com/53825204/220709391-7d0185d3-4aca-4fbe-bbaa-85fb3e04b9f0.png)



# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-507](https://user-images.githubusercontent.com/53825204/220709462-f5681997-a336-4055-8b7d-ea5055567cc7.png)

![image-508](https://user-images.githubusercontent.com/53825204/220709492-093d12d5-6e64-4da2-96c5-781f644d6a5e.png)

![image-509](https://user-images.githubusercontent.com/53825204/220709514-24597a30-cdc7-42d9-9c9a-bc0be53762ac.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-510](https://user-images.githubusercontent.com/53825204/220709610-607a8849-cf08-4c29-b1cc-4ad0021e16f9.png)

![image-511](https://user-images.githubusercontent.com/53825204/220709624-f0fec524-c16d-4b29-bf5b-0a6e26e81438.png)


1.3 Generate Limit State Function object: Define > Limit State Function


![image-512](https://user-images.githubusercontent.com/53825204/220710285-2c39688a-1bd5-4f57-8f2d-5604dd4eb68e.png)



![image-513](https://user-images.githubusercontent.com/53825204/220709691-aa901efe-e388-4d47-91f3-2883dbbcc721.png)


# **2. Prepare for Point Estimation Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-514](https://user-images.githubusercontent.com/53825204/220709900-f7a39db0-7166-491f-85e8-fb24de9e87a5.png)

![image-515](https://user-images.githubusercontent.com/53825204/220709907-b225760d-4070-4489-8157-0916f9891182.png)



2.2 Generate Output object: Analysis > Output


![image-516](https://user-images.githubusercontent.com/53825204/220710340-44f7fba3-9ae8-4af6-9ae1-ddd448dfb267.png)

![image-517](https://user-images.githubusercontent.com/53825204/220710361-8c8266c5-fb75-4d25-95e2-1469623f5881.png)


2.3 Generate Point Estimation Analysis object: Analysis > Point Estimation Analysis

![image-518](https://user-images.githubusercontent.com/53825204/220710435-c5ac8d1e-114f-48c2-abff-11f2d11756e7.png)

![image-519](https://user-images.githubusercontent.com/53825204/220710446-c9b8ed11-6fcd-4d13-b0e8-0dba3f217130.png)



2.4 Run this Point Estimation Analysis object.


2.5 Show text result:


![image-520](https://user-images.githubusercontent.com/53825204/220710893-f5dd6520-b83b-46e7-9d4f-d3c405df634a.png)




# **3. References**

[1] Li HS, Lü ZZ, Yuan XK. Nataf transformation based point estimate method. Chinese Sci Bull 2008;53:2586–92. https://doi.org/10.1007/s11434-008-0351-0.