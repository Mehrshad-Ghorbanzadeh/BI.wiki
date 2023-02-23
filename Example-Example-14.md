# **Example 14**

[0. Example 14](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-14/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-14#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-14#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-14#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-14#4-references)

# **0. Example 14**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-600](https://user-images.githubusercontent.com/53825204/220837143-f1e01bdb-99fc-4931-8d3b-4064a17731fd.png)




Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.



![image-601](https://user-images.githubusercontent.com/53825204/220837172-80ea1c9a-1316-4c5c-a16e-3f77aee0c885.png)




The probability density function for random variables is in accordance with Eq. (2).


![image-602](https://user-images.githubusercontent.com/53825204/220837204-a4d22032-18e3-47d5-b64e-d41bd705c27d.png)





# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-603](https://user-images.githubusercontent.com/53825204/220837234-84fe44b3-6059-47aa-bd6b-20343687a159.png)

![image-604](https://user-images.githubusercontent.com/53825204/220837246-ae342150-18bf-4992-9f0f-d611cf767355.png)

![image-605](https://user-images.githubusercontent.com/53825204/220837271-7b0b8f31-d5a7-404f-a1df-63a0052f04db.png)



![image-606](https://user-images.githubusercontent.com/53825204/220837288-42ad5b77-72fc-4e1e-8842-db2c6ae1a508.png)



1.2 Generate Correlation Coefficient object: Define > Correlation


![image-607](https://user-images.githubusercontent.com/53825204/220837313-5d025f66-d43d-4533-8608-e0b00c17bdbd.png)


![image-608](https://user-images.githubusercontent.com/53825204/220837317-0c31ccd8-51be-4ea5-8fd8-323a6cca0240.png)


1.3 Generate Response object: Define > Response


![image-609](https://user-images.githubusercontent.com/53825204/220837383-eece633c-61de-460a-ae9c-89163c7dc373.png)

![image-610](https://user-images.githubusercontent.com/53825204/220837408-4b70eb4c-0452-4908-b976-6aa226dfcb06.png)


1.4 Generate Limit State Function object: Define > Limit State Function

![image-611](https://user-images.githubusercontent.com/53825204/220837445-3b1d4c22-3a33-4399-8392-cf1eff4681a0.png)


![image-612](https://user-images.githubusercontent.com/53825204/220837453-d8509de1-7bf1-429b-a95c-e51375b48923.png)



# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-613](https://user-images.githubusercontent.com/53825204/220837488-eabc0194-4617-4998-9461-2f060d932c5d.png)



![image-614](https://user-images.githubusercontent.com/53825204/220837513-03defe4e-cdcf-4447-8d60-f17adb7478f2.png)


2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-615](https://user-images.githubusercontent.com/53825204/220836668-e4e14edc-0dd4-4cc8-b8f4-57267f4bcd5d.png)

![image-616](https://user-images.githubusercontent.com/53825204/220836675-97933e61-3f2c-45c3-a3f1-c3020da925ef.png)



2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher

![image-617](https://user-images.githubusercontent.com/53825204/220837549-3bf27fb7-bdc6-40a9-8b82-1bac2ae40d24.png)

![image-618](https://user-images.githubusercontent.com/53825204/220837558-4792522e-0369-44d0-8df5-4f46c2b45223.png)



2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-619](https://user-images.githubusercontent.com/53825204/220837677-ee37c5f5-8663-48c3-b46d-9afa09c1f989.png)

![image-620](https://user-images.githubusercontent.com/53825204/220837683-80a7a272-5565-482d-b89d-a6dd10760ea6.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert name of previous object, which is created in steps 2.4.


![image-621](https://user-images.githubusercontent.com/53825204/220837748-70638233-ee0e-4e4b-a7c9-9919ea43671e.png)

![image-622](https://user-images.githubusercontent.com/53825204/220837772-b2ff992c-18a4-471c-98ed-f8ed15bd478b.png)

2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-623](https://user-images.githubusercontent.com/53825204/220837812-19fbc55a-ff28-4e68-b833-f65251ffe822.png)

![image-624](https://user-images.githubusercontent.com/53825204/220837827-157711c8-2710-4351-957d-529505ac4e8c.png)

2.7 Generate Output object: Analysis > Output

![image-624](https://user-images.githubusercontent.com/53825204/220837863-a1ef6b77-0019-44dd-9338-a7f36b50331b.png)

![image-625](https://user-images.githubusercontent.com/53825204/220837869-9c2e0f07-d892-43c4-ba4d-0a63b21bcb1e.png)

2.8 Generate FORM Analysis object: Analysis > FORM Analysis

![image-626](https://user-images.githubusercontent.com/53825204/220837905-61e16782-7f00-477b-9db4-f26cc95891da.png)

![image-627](https://user-images.githubusercontent.com/53825204/220837909-dc5dba38-dabb-44ba-822e-ba90ed1a03a5.png)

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