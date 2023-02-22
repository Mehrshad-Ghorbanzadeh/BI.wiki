# **Example 4**

[0. Example 4](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-4/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-4#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-4#2-prepare-for-form-analysis)

[3. Prepare for FOTM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-4#3-prepare-for-fotm-analysis)

[4. Prepare for Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-4#4-prepare-for-sampling-analysis)

[5. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-4#5-prepare-for-optimization-analysis)

[6. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-4#6-references)

# **0. Example 4**

This example has a linear limit state function in physical space as Eq. (1) [1,2].

![image-328](https://user-images.githubusercontent.com/53825204/220681672-3182c25e-4975-4b40-99e4-b37edd5ea4e9.png)



Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.

![image-329](https://user-images.githubusercontent.com/53825204/220681726-e91253fa-8910-4d74-94a6-a01602cb1ff0.png)




The probability density function for random variables is in accordance with Eq. (2) to Eq. (4).

![image-330](https://user-images.githubusercontent.com/53825204/220681871-6da00d91-54cd-4dae-b8b7-95e42e04e1f2.png)



# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-331](https://user-images.githubusercontent.com/53825204/220681982-8e777c6b-fa45-479e-9b1e-331325096b24.png)

![image-332](https://user-images.githubusercontent.com/53825204/220682072-cbd0db8d-e570-4d1f-bf1d-b6d610e1a29c.png)

![image-333](https://user-images.githubusercontent.com/53825204/220682161-53f04b2b-175d-4cde-8b44-c9a8bbbd66f6.png)

![image-334](https://user-images.githubusercontent.com/53825204/220682234-021289c4-e41b-4e5d-8a39-7d193914208f.png)


1.2 Generate Correlation Coefficient object: Define > Correlation


![image-335](https://user-images.githubusercontent.com/53825204/220682346-a8619343-e999-4d3c-bd93-b2e2b2081f23.png)

![image-336](https://user-images.githubusercontent.com/53825204/220682411-d48c232a-84d3-4284-9e47-88b7288ed8f6.png)




1.3 Generate Limit State Function object: Define > Limit State Function

![image-337](https://user-images.githubusercontent.com/53825204/220682465-62e69a1c-4b44-4b84-bda3-8a923d3df9a1.png)

![image-338](https://user-images.githubusercontent.com/53825204/220682525-4470a22a-a695-4d20-827e-32b809483ba8.png)



# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-339](https://user-images.githubusercontent.com/53825204/220682645-98e31084-86c2-46d2-8204-d3db580948a7.png)

![image-340](https://user-images.githubusercontent.com/53825204/220682687-72b84466-7b67-4b0b-9896-77799348cde0.png)


2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-341](https://user-images.githubusercontent.com/53825204/220682757-88909b6f-809a-4c9e-96cd-c25228b4b900.png)

![image-342](https://user-images.githubusercontent.com/53825204/220682826-fc4364a7-9a87-4cfe-acc0-83b60ee11612.png)


2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher

![image-343](https://user-images.githubusercontent.com/53825204/220682892-6e7ce434-6073-4ad5-88f9-8acf8b16a1fc.png)

![image-344](https://user-images.githubusercontent.com/53825204/220682979-d780b191-c407-40aa-bf21-b422888e0799.png)


2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-345](https://user-images.githubusercontent.com/53825204/220683041-bb114d01-e60c-42ac-84d1-45ce7f53ff80.png)

![image-346](https://user-images.githubusercontent.com/53825204/220683127-448ef945-95ed-4eaf-95b3-f3c71b184457.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.

![image-347](https://user-images.githubusercontent.com/53825204/220683239-436e9fe4-364d-4792-b387-a2b96acbd649.png)

![image-348](https://user-images.githubusercontent.com/53825204/220683314-6df3cba9-9aaf-4b63-b6ad-94f863b8482b.png)




2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-349](https://user-images.githubusercontent.com/53825204/220683369-295c600a-b886-4da2-aad8-59eb29602efd.png)

![image-350](https://user-images.githubusercontent.com/53825204/220683474-4f690760-bcf3-4392-aa99-7e5f08bdc9ee.png)



2.7 Generate Output object: Analysis > Output

![image-351](https://user-images.githubusercontent.com/53825204/220683551-d5e612b8-8641-48b8-8ad8-2745200a0d46.png)

![image-352](https://user-images.githubusercontent.com/53825204/220683623-2575a6a7-d233-4248-bf8c-0e78b8eb8394.png)


2.8 Generate FORM Analysis object: Analysis > FORM Analysis


![image-353](https://user-images.githubusercontent.com/53825204/220683683-82637978-c106-417a-aaaa-44abaa3d1a12.png)

![image-354](https://user-images.githubusercontent.com/53825204/220683737-9df37307-e6d6-4772-a55a-5e21b4507bb8.png)


2.9 Run this FORM Analysis object.

2.10 Show Plot result:

![image-355](https://user-images.githubusercontent.com/53825204/220683844-9eb7a588-7322-4d7f-87d8-46508cd8f50b.png)




2.11 Show text result:

![image-356](https://user-images.githubusercontent.com/53825204/220683887-e4d4c535-d2f2-4a2a-a467-1a3d32ca56d2.png)


# **3. Prepare for FOTM Analysis**


3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output


![image-357](https://user-images.githubusercontent.com/53825204/220684100-b32f922e-3f75-4f87-86ac-570938c56b7d.png)

![image-358](https://user-images.githubusercontent.com/53825204/220684133-ee8c3ec8-9999-4d44-919c-1da9ce2cedfd.png)




3.3 Generate FOTM Analysis object: Analysis > FOTM Analysis

![image-359](https://user-images.githubusercontent.com/53825204/220684176-1a06fa08-01dc-4742-b8d7-eff18c7f7e13.png)

![image-360](https://user-images.githubusercontent.com/53825204/220684211-a5efe347-f52a-486d-8612-8fff3038dd0a.png)




3.4 Run this FOTM Analysis object.

3.5 Show Plot result:

![image-361](https://user-images.githubusercontent.com/53825204/220684315-d09d5377-774e-4dd3-8696-eb099e4ca04a.png)




3.6 Show text result:


![image-362](https://user-images.githubusercontent.com/53825204/220684380-ada0c29d-ec71-49fe-bce8-2f4d3bb27769.png)



# **4. Prepare for Sampling Analysis**


4.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

4.2 Generate Random Number Generator object: Analysis > Random Number Gen

![image-363](https://user-images.githubusercontent.com/53825204/220684540-2b44129c-f013-4acc-968f-aff31969f22d.png)

![image-364](https://user-images.githubusercontent.com/53825204/220684581-50c283bb-7266-4e93-8554-a80dc2deee7b.png)


4.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator

![image-365](https://user-images.githubusercontent.com/53825204/220684695-bb79bdd1-380b-4dbe-a05b-2980c2a51d3c.png)

![image-366](https://user-images.githubusercontent.com/53825204/220684750-161a91e6-5413-410a-810c-6cf05d792e1e.png)


4.4 Generate Output object: Analysis > Output

![image-367](https://user-images.githubusercontent.com/53825204/220684811-3fec9b19-7fa9-406c-9256-ddceccdaa146.png)

![image-368](https://user-images.githubusercontent.com/53825204/220684852-e1660ca3-2319-4619-b9ca-9a444512521b.png)



4.5 Generate Sampling Analysis object: Analysis > Sampling Analysis

![image-369](https://user-images.githubusercontent.com/53825204/220684918-950844d0-9ca3-4e26-9610-894314087c20.png)


![image-370](https://user-images.githubusercontent.com/53825204/220684983-767d40fd-b8b7-4b41-add1-d2d4638f15fd.png)




4.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

4.7 Show Plot result:


![image-371](https://user-images.githubusercontent.com/53825204/220685066-1ec26975-0130-4d93-9941-233928ee05c4.png)



4.8 Show text result:

![image-372](https://user-images.githubusercontent.com/53825204/220685132-a3852e54-ce1d-40bd-9317-2842c0ff6c0e.png)


# **5. Prepare for Optimization Analysis**


5.1 Generate Output object: Analysis > Output

![image-373](https://user-images.githubusercontent.com/53825204/220689699-4f4e0108-a30d-448d-a9b8-2eba6b130de6.png)

![image-374](https://user-images.githubusercontent.com/53825204/220689753-af4d2aaf-24e4-420d-b186-426e1bc774a0.png)


5.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method

![image-375](https://user-images.githubusercontent.com/53825204/220689796-fffc1fa7-8844-45c7-ba10-3b8b2d31f980.png)

![image-376](https://user-images.githubusercontent.com/53825204/220689829-abb8fdb0-17e7-4702-ba74-a9226efdca2d.png)



SLSQP Method

![image-377](https://user-images.githubusercontent.com/53825204/220689870-82206929-1551-43f4-b2f8-57ff34878a66.png)

![image-378](https://user-images.githubusercontent.com/53825204/220689888-dd4aab1c-5ad3-448c-bedd-78a12d5b2509.png)


COBYLA Method

![image-379](https://user-images.githubusercontent.com/53825204/220689951-76f26e5b-4d52-46be-be19-3a456653d83f.png)


![image-380](https://user-images.githubusercontent.com/53825204/220689999-33321983-cb0d-4e8e-8cab-97026c5eefc3.png)




5.3 Run this Optimization object.

5.4 Show the Plot and Text result of each method:

TRSQP Method


![image-381](https://user-images.githubusercontent.com/53825204/220690149-c7ef9121-59e7-40d6-abc4-32d2ba9fd5ae.png)



SLSQP Method

![image-382](https://user-images.githubusercontent.com/53825204/220690203-065d2f12-107b-4760-ba07-3ed50cec22ce.png)





COBYLA Method

![image-383](https://user-images.githubusercontent.com/53825204/220690229-27dacaf7-0867-4927-a79a-488b0beaa82b.png)




# **6. References**

[1] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.

[2] Fan W, Wei J, Ang AH-S, Li Z. Adaptive estimation of statistical moments of the responses of random systems. Probabilistic Eng Mech 2016;43:50–67. https://doi.org/10.1016/j.probengmech.2015.10.005.