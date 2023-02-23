# **Example 17**

[0. Example 17](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-17/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-17#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-17#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-17#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-17#4-references)

# **0. Example 17**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-629](https://user-images.githubusercontent.com/53825204/220854458-f7eb32f9-e0a4-4b35-91fb-3a07ad8c64f4.png)






Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-630](https://user-images.githubusercontent.com/53825204/220854472-34d965aa-2cb1-44fd-b5b4-b5a3a0b9451f.png)



The probability density function for random variables is in accordance with Eq. (2).



![image-631](https://user-images.githubusercontent.com/53825204/220854492-90ace059-d1ba-4a70-9522-3b5a30ff3d17.png)






# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-632](https://user-images.githubusercontent.com/53825204/220854524-d6673d6a-d9fd-40e6-b802-abdb34da13d1.png)

![image-633](https://user-images.githubusercontent.com/53825204/220854551-e4b42767-08ca-4efb-abc4-2f013e4501f4.png)

![image-634](https://user-images.githubusercontent.com/53825204/220854563-ee2edf4e-9775-4e92-856c-a8fb0350c1af.png)


![image-635](https://user-images.githubusercontent.com/53825204/220854604-d0704eae-46de-4e4b-9e72-14e4413de825.png)

![image-636](https://user-images.githubusercontent.com/53825204/220854611-d33d8401-a2c2-43d4-9b9e-c8e98d57ee78.png)

![image-637](https://user-images.githubusercontent.com/53825204/220854650-f7d4d180-1186-4530-bcda-419e150b8f02.png)



![image-638](https://user-images.githubusercontent.com/53825204/220854655-24c9c59a-031e-4ed7-a460-f790649d57a4.png)


![image-639](https://user-images.githubusercontent.com/53825204/220854689-747b2400-7bc9-490d-b2a5-a59a1679b6ea.png)


![image-640](https://user-images.githubusercontent.com/53825204/220854696-508b5553-6789-4b94-a14e-63a283f9000b.png)

![image-641](https://user-images.githubusercontent.com/53825204/220854750-7e4f4588-de45-4e76-9504-27b5f7517bfd.png)


![image-642](https://user-images.githubusercontent.com/53825204/220854759-9125abc2-7f5b-4a4d-8ec7-3b9feefb7a4d.png)




1.2 Generate Correlation Coefficient object: Define > Correlation


![image-643](https://user-images.githubusercontent.com/53825204/220854817-7effeb12-4d24-4c50-8e6b-40fea911698d.png)


![image-644](https://user-images.githubusercontent.com/53825204/220854822-4d1f6252-bde7-4986-bb0a-182cc6ef5c49.png)



1.3 Generate Response object: Define > Response


![image-645](https://user-images.githubusercontent.com/53825204/220854892-ca008362-55be-48ca-bf76-f9ef9a40df62.png)



![image-646](https://user-images.githubusercontent.com/53825204/220854898-aa6086a8-7428-4f88-92fb-80cea3d8fe23.png)





1.4 Generate Limit State Function object: Define > Limit State Function


![image-647](https://user-images.githubusercontent.com/53825204/220854959-90017ad2-31a1-4479-8d37-94450a1bfe28.png)


![image-648](https://user-images.githubusercontent.com/53825204/220854971-b73f3ab9-327c-4ef9-8a4c-9594b71ead31.png)




# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-649](https://user-images.githubusercontent.com/53825204/220855007-3ac2f1ac-89a1-4c7c-8696-b26f1e42185c.png)


![image-650](https://user-images.githubusercontent.com/53825204/220855013-9ce94018-7f9f-4c30-8d8c-ed289c00ef11.png)



2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-651](https://user-images.githubusercontent.com/53825204/220855052-de0a3477-3f8e-4e03-ba13-0bd20757026a.png)


![image-652](https://user-images.githubusercontent.com/53825204/220855081-7938979c-d55f-4291-9356-1fa93072bb58.png)




2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-653](https://user-images.githubusercontent.com/53825204/220855116-e615e61d-3aa2-4272-80fb-a86be71eef10.png)



![image-654](https://user-images.githubusercontent.com/53825204/220855124-1aa96630-2fef-49a1-8586-59c9614fb8b6.png)




2.4 Generate Merit Checker object: Analysis > Merit Checker


![image-655](https://user-images.githubusercontent.com/53825204/220855166-d419f99e-c09c-4c2e-81a9-916e9a791332.png)


![image-656](https://user-images.githubusercontent.com/53825204/220855175-1cb7deff-10db-427b-acf2-64616f115067.png)





2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.


![image-657](https://user-images.githubusercontent.com/53825204/220855214-0f68830a-b415-4a7f-8091-132c7b6250b9.png)



![image-658](https://user-images.githubusercontent.com/53825204/220855228-1314f3f9-6ea8-4f7c-9c7d-a8400538c765.png)



2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.


![image-659](https://user-images.githubusercontent.com/53825204/220855283-9527aefc-f64d-46ff-b50c-df4ba8982c2d.png)




![image-660](https://user-images.githubusercontent.com/53825204/220855290-4913b296-fd23-418c-8b34-f86c16f65295.png)





2.7 Generate Output object: Analysis > Output

![image-661](https://user-images.githubusercontent.com/53825204/220855320-56c0c788-196a-4ec6-9f39-6ef19f6dd25e.png)


![image-662](https://user-images.githubusercontent.com/53825204/220855342-fc24846f-3d21-4d03-9e5f-b15fdf1946a6.png)









2.8 Generate FORM Analysis object: Analysis > FORM Analysis 

![image-663](https://user-images.githubusercontent.com/53825204/220855438-4d474a57-c58c-4019-9ab0-86c1f697772b.png)


![image-664](https://user-images.githubusercontent.com/53825204/220855462-e6a727a1-c740-457d-b8af-3f589501765b.png)



2.9 Run this FORM Analysis object.


2.10 Show Plot result:



![image-665](https://user-images.githubusercontent.com/53825204/220855494-45dc8ce4-7521-45dc-a231-247e6289b786.png)





2.11 Show text result:


![image-666](https://user-images.githubusercontent.com/53825204/220868258-1edea6fa-6b66-4375-80ac-7b7a25872de0.png)


# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output

![image-667](https://user-images.githubusercontent.com/53825204/220868298-86b81e9a-1ba1-43db-8e69-bf3bc06bd16a.png)


![image-668](https://user-images.githubusercontent.com/53825204/220868311-6f61e29a-375e-4b5a-8897-3a5ae6534273.png)



3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method

![image-669](https://user-images.githubusercontent.com/53825204/220868352-0364bf61-283f-4f08-9add-b3ad7c916ce1.png)

![image-670](https://user-images.githubusercontent.com/53825204/220868371-1a854c29-23fe-4729-8eb4-bc54b98fa242.png)


SLSQP Method

![image-671](https://user-images.githubusercontent.com/53825204/220868473-b309c48a-2a4a-4cdd-9437-b325892db640.png)

![image-672](https://user-images.githubusercontent.com/53825204/220868505-c7eb0923-fd2e-495b-ae76-ccd087c6842e.png)


COBYLA Method

![image-673](https://user-images.githubusercontent.com/53825204/220868523-918700e6-1010-4952-a4b6-8c37e540caff.png)

![image-674](https://user-images.githubusercontent.com/53825204/220868542-d59035d6-6f88-41df-ac02-9080afee928a.png)


3.3 Run this Optimization object.

3.4 Show the Plot and Text result of each method:


TRSQP Method

![image-675](https://user-images.githubusercontent.com/53825204/220868559-f311c1d8-0c7f-4d5b-bb2e-50b573ecd876.png)

![image-676](https://user-images.githubusercontent.com/53825204/220868606-386f989a-2780-49c3-b025-76504772a253.png)




SLSQP Method


![image-677](https://user-images.githubusercontent.com/53825204/220868655-ca07ecc5-71bd-47c1-875f-79c99b3ff19d.png)



![image-678](https://user-images.githubusercontent.com/53825204/220868694-bb14d0d6-ae93-4854-883d-2b7f165c3d2d.png)



COBYLA Method


![image-679](https://user-images.githubusercontent.com/53825204/220868741-cdd8a5aa-a80b-465b-b70d-8c9b22189a63.png)

![image-680](https://user-images.githubusercontent.com/53825204/220868801-9c0b7f0b-2733-4f16-87c8-d72bbc912473.png)




# **4. References**

[1] SCHMIT LA, FARSHI B. Some Approximation Concepts for Structural Synthesis. AIAA J 1974;12:692–9. https://doi.org/10.2514/3.49321.