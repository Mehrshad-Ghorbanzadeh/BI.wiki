# **Example 15**

[0. Example 15](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-15/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-15#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-15#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-15#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-15#4-references)

# **0. Example 15**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-644](https://user-images.githubusercontent.com/53825204/220839298-dad296fa-da85-4ec2-8411-b247e21872be.png)





Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.

![image-645](https://user-images.githubusercontent.com/53825204/220839344-7e548d65-d1d4-4bf0-9e96-9d10cd2c179e.png)



The probability density function for random variables is in accordance with Eq. (2).



![image-646](https://user-images.githubusercontent.com/53825204/220839388-80541d49-4ad1-4b12-b05b-2e91acdc81ac.png)





# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-647](https://user-images.githubusercontent.com/53825204/220839427-45ae6836-9928-475b-bdd7-c258037bae17.png)

![image-648](https://user-images.githubusercontent.com/53825204/220839441-bcf38f5f-d558-433d-9407-6876dcef3bd2.png)

![image-649](https://user-images.githubusercontent.com/53825204/220839447-abb7b352-4461-4dbb-8bae-ef372557f748.png)




1.2 Generate Correlation Coefficient object: Define > Correlation


![image-650](https://user-images.githubusercontent.com/53825204/220839494-d68b4b6d-6866-4557-ab6e-c1ae1e2097d4.png)


![image-651](https://user-images.githubusercontent.com/53825204/220839502-7e09bd12-bbf5-4e50-baa8-fedba8fa4ddf.png)

1.3 Generate Response object: Define > Response

![image-652](https://user-images.githubusercontent.com/53825204/220839527-d51d175e-a518-4aa6-afa8-315890b0a957.png)

![image-653](https://user-images.githubusercontent.com/53825204/220839537-e302466e-63cd-4357-b624-c9cc05e4c29d.png)



1.4 Generate Limit State Function object: Define > Limit State Function


![image-654](https://user-images.githubusercontent.com/53825204/220839560-23263e46-3b27-4df3-87d3-5c515fd25a80.png)



![image-655](https://user-images.githubusercontent.com/53825204/220839580-ad5c4584-6d52-4c42-887b-fac4d7c48fef.png)


# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer


![image-656](https://user-images.githubusercontent.com/53825204/220839599-d693a38c-0ddb-4e8e-b4f0-004998f597f2.png)



![image-657](https://user-images.githubusercontent.com/53825204/220839615-2a7302ab-11f3-450a-80c6-239ef432950b.png)



2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-658](https://user-images.githubusercontent.com/53825204/220839628-7eeab91c-e8c9-413e-8d4c-49e612ae3763.png)


![image-659](https://user-images.githubusercontent.com/53825204/220839648-f4e53256-4271-4bc0-aa86-cb7b9df21895.png)


2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher

![image-660](https://user-images.githubusercontent.com/53825204/220839672-eaf071a4-f3c2-45aa-9566-e9df88ba9123.png)


![image-661](https://user-images.githubusercontent.com/53825204/220839679-3964c53d-849b-48f0-8f91-480d1af0220e.png)


2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-662](https://user-images.githubusercontent.com/53825204/220839709-2fe57056-fcc7-418f-b9a8-d0aad7452a5f.png)

![image-663](https://user-images.githubusercontent.com/53825204/220839728-5f505e91-2940-48dd-acca-a4c5dfb8ea32.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert name of previous object, which is created in steps 2.4.


![image-664](https://user-images.githubusercontent.com/53825204/220839756-c2c05e52-7abf-4c4e-b781-78b4618a9aad.png)


![image-665](https://user-images.githubusercontent.com/53825204/220839766-6c3d26bc-3a6b-428c-9356-8ccb15e23b85.png)


2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.


![image-666](https://user-images.githubusercontent.com/53825204/220839795-07892fa3-d05e-4f56-b9dc-a569ecc0cf32.png)


![image-667](https://user-images.githubusercontent.com/53825204/220839809-fff8c250-cc8c-4197-9315-f4a0412314fd.png)


2.7 Generate Output object: Analysis > Output

![image-668](https://user-images.githubusercontent.com/53825204/220839840-6d8db2ca-8e54-4c3e-94a2-321e5b357e42.png)

![image-669](https://user-images.githubusercontent.com/53825204/220839856-f2a5128b-8dd0-4ac6-99b1-01773077cf47.png)




2.8 Generate FORM Analysis object: Analysis > FORM Analysis






2.9 Run this FORM Analysis object.


2.10 Show Plot result:


![image-628](https://user-images.githubusercontent.com/53825204/220837958-023aaefc-aebf-4a29-945c-210c488cbdd1.png)

2.11 Show text result:


![image-629](https://user-images.githubusercontent.com/53825204/220837994-ebd1a645-71c4-48c3-833b-5a7853cce822.png)

# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output

![image-630](https://user-images.githubusercontent.com/53825204/220838040-42001660-34d6-4dec-86f8-ee1dcc236245.png)


![image-631](https://user-images.githubusercontent.com/53825204/220838059-6e44d8dd-bd3c-4686-8d06-20f87670cd58.png)

3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method

![image-632](https://user-images.githubusercontent.com/53825204/220838095-6a7f0c3d-4186-4850-af72-6993754e9f65.png)

![image-633](https://user-images.githubusercontent.com/53825204/220838117-0413a2d1-6442-470e-b636-2942426674e4.png)


SLSQP Method

![image-634](https://user-images.githubusercontent.com/53825204/220838151-431018f2-09e1-42a3-8937-b629b0d0126d.png)


![image-635](https://user-images.githubusercontent.com/53825204/220838170-c35cfa92-1650-44af-a962-dabeacb28a47.png)


COBYLA Method

![image-636](https://user-images.githubusercontent.com/53825204/220838196-5b413cf4-13b2-4385-b305-250d1958fc04.png)

![image-637](https://user-images.githubusercontent.com/53825204/220838216-57388903-ebed-4fc6-9c0d-bc235dd50be5.png)


3.3 Run this Optimization object.

3.4 Show Plot and Text result of each method:


TRSQP Method


![image-638](https://user-images.githubusercontent.com/53825204/220838263-24fbaed6-ad5a-489b-9105-f2bb66b9cdde.png)

![image-639](https://user-images.githubusercontent.com/53825204/220838301-01e35621-bdb0-4f19-a408-b16283c950c3.png)

SLSQP Method


![image-640](https://user-images.githubusercontent.com/53825204/220838323-4ba2e35a-6144-40d7-8ac1-c1c797259bab.png)

![image-641](https://user-images.githubusercontent.com/53825204/220838342-45b9ca13-6ca2-48a9-8b3c-9233676500b2.png)


COBYLA Method



![image-642](https://user-images.githubusercontent.com/53825204/220838378-50b3054e-a3e1-44bf-80c7-7dd02826f60b.png)

![image-643](https://user-images.githubusercontent.com/53825204/220838385-c58bbecc-0b34-4017-ae90-db8254146e46.png)



# **4. References**

none