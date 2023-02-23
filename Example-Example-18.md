# **Example 18**

[0. Example 18](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-18/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-18#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-18#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-18#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-18#4-references)

# **0. Example 18**

This example has a linear limit state function in physical space as Eq. (1) [1].



![image-681](https://user-images.githubusercontent.com/53825204/220868985-bf01f0ab-5c9e-421b-a217-f8739dcd7f32.png)





Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-682](https://user-images.githubusercontent.com/53825204/220869014-d7ad26c4-7b4a-4373-b676-bca8233f9519.png)



The probability density function for random variables is in accordance with Eq. (2).




![image-683](https://user-images.githubusercontent.com/53825204/220869032-d85ec0cc-8989-47bd-83d3-4e050b49986d.png)





# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-684](https://user-images.githubusercontent.com/53825204/220869064-5ba3064b-d5ad-4caf-8a8a-5e151b041296.png)

![image-685](https://user-images.githubusercontent.com/53825204/220869098-f9a5e66a-4745-4c01-b531-5b797925f3ba.png)


![image-686](https://user-images.githubusercontent.com/53825204/220869117-bd2ed512-d137-4be9-bbbc-b5284e596664.png)


![image-687](https://user-images.githubusercontent.com/53825204/220869164-449c2170-0e97-4c35-89dd-920244a7e846.png)


![image-688](https://user-images.githubusercontent.com/53825204/220869205-ac3c3556-88c5-42b7-aa04-6cab1a158a1c.png)


![image-689](https://user-images.githubusercontent.com/53825204/220869286-6e0a5582-acf1-4eda-a047-64ee918a9aa1.png)


![image-690](https://user-images.githubusercontent.com/53825204/220869300-327ffb43-d3f9-4908-bb4f-d4cba62063f0.png)

![image-691](https://user-images.githubusercontent.com/53825204/220869344-b7fb43f9-bd88-4768-8496-d3038d591b8b.png)



![image-692](https://user-images.githubusercontent.com/53825204/220869371-f8897ef5-3d72-4977-abb6-767921a4db77.png)




1.2 Generate Correlation Coefficient object: Define > Correlation

![image-693](https://user-images.githubusercontent.com/53825204/220869398-bbead047-74ed-46d1-9ca5-c2a91ce69558.png)


![image-694](https://user-images.githubusercontent.com/53825204/220869424-487f0e31-785d-4582-8ed6-657a5a9dfa50.png)



1.3 Generate Response object: Define > Response

![image-695](https://user-images.githubusercontent.com/53825204/220869444-e76d1992-98a2-4fcf-91c3-16d79df245b5.png)


![image-696](https://user-images.githubusercontent.com/53825204/220869470-48998944-727c-4342-b80c-fd9098392370.png)




1.4 Generate Limit State Function object: Define > Limit State Function


![image-697](https://user-images.githubusercontent.com/53825204/220869501-8131b175-0914-4dff-9140-bb70341ba9e0.png)


![image-698](https://user-images.githubusercontent.com/53825204/220869533-ca010049-dc99-4f20-a6fb-3dd8df932646.png)



# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-699](https://user-images.githubusercontent.com/53825204/220869564-3fd6e6e4-5b1b-4ddb-bd4c-9a94c5b87d1e.png)



![image-700](https://user-images.githubusercontent.com/53825204/220869579-9e8ef809-7dd6-40f2-b753-69109f510553.png)





2.2 Generate Convergence Checker object: Analysis > Convergence Checker


![image-701](https://user-images.githubusercontent.com/53825204/220869641-8639a028-c0d3-4a20-87f8-e99299517e62.png)



![image-702](https://user-images.githubusercontent.com/53825204/220869656-b263a3d4-75a8-4887-8ef8-199d1842fc3d.png)


2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-703](https://user-images.githubusercontent.com/53825204/220869700-3417b14b-4f49-4561-a73c-1c32dacf4e26.png)


![image-704](https://user-images.githubusercontent.com/53825204/220869730-2431e76a-cee5-4730-9908-aa7d5d03fb7d.png)



2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-705](https://user-images.githubusercontent.com/53825204/220869755-f69cc8d6-f6dc-45f1-8fc4-f6a209a7b96d.png)

![image-706](https://user-images.githubusercontent.com/53825204/220869767-3e0a9223-8375-45c9-89f6-fc78b1199930.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.


![image-707](https://user-images.githubusercontent.com/53825204/220869812-75dc65a4-fb7e-4d49-8bad-9cbebfb59940.png)



![image-708](https://user-images.githubusercontent.com/53825204/220869828-4dd4d44d-bd88-4bf4-acab-95a2aa0bd55d.png)



2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.


![image-709](https://user-images.githubusercontent.com/53825204/220869877-907eddf6-5d99-4831-8ce7-f2d442592f7d.png)



![image-710](https://user-images.githubusercontent.com/53825204/220869898-4a387e27-c62d-4df6-812c-115ad8d40e64.png)




2.7 Generate Output object: Analysis > Output

![image-711](https://user-images.githubusercontent.com/53825204/220869943-bd464696-d738-47fa-a304-d0b4260c0110.png)



![image-712](https://user-images.githubusercontent.com/53825204/220869955-a27f1956-ce9d-4345-90f7-2140f7c28881.png)





2.8 Generate FORM Analysis object: Analysis > FORM Analysis 


![image-713](https://user-images.githubusercontent.com/53825204/220869989-248bb08f-7f4c-4115-846c-9c334d7c11df.png)


![image-714](https://user-images.githubusercontent.com/53825204/220870016-f4fcff09-bc85-463a-82a0-484998098dd0.png)




2.9 Run this FORM Analysis object.


2.10 Show Plot result:





![image-715](https://user-images.githubusercontent.com/53825204/220870116-91d4c5a9-9e6b-422f-9108-8e584e0003f1.png)






2.11 Show text result:

![image-716](https://user-images.githubusercontent.com/53825204/220870151-cdcb4671-4e32-493a-9041-bfb9dc98d65c.png)





# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output


![image-717](https://user-images.githubusercontent.com/53825204/220870203-54e4812f-960f-4499-8ed0-078907cf5a86.png)


![image-718](https://user-images.githubusercontent.com/53825204/220870226-6782cff7-9634-4e3d-af41-cf320a76ff02.png)




3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method

![image-719](https://user-images.githubusercontent.com/53825204/220870280-eac7a873-50ae-444e-ba22-56b75608affc.png)


![image-720](https://user-images.githubusercontent.com/53825204/220870305-80b903b6-ea4d-49fb-b716-8260ed19a613.png)





SLSQP Method

![image-721](https://user-images.githubusercontent.com/53825204/220870331-80cf307f-b5f7-4770-97bd-914563d80d22.png)



![image-722](https://user-images.githubusercontent.com/53825204/220870359-c1177600-4132-44db-8078-2c9ef3b53a59.png)



COBYLA Method


![image-723](https://user-images.githubusercontent.com/53825204/220870503-51b9a5ec-b658-46a3-b586-4f2897d073db.png)


![image-724](https://user-images.githubusercontent.com/53825204/220870435-049c88d7-c947-4450-97e7-b944daead934.png)



3.3 Run this Optimization object.

3.4 Show the Plot and Text result of each method:


TRSQP Method


![image-725](https://user-images.githubusercontent.com/53825204/220870550-0230ef1c-6ef0-40d6-bc35-27c8dc28a561.png)

![image-726](https://user-images.githubusercontent.com/53825204/220870588-61ff17ec-f49b-462c-a046-1777c54807c5.png)




SLSQP Method



![image-727](https://user-images.githubusercontent.com/53825204/220870630-9b60623c-0331-4980-9717-7c62091802f4.png)

![image-728](https://user-images.githubusercontent.com/53825204/220870643-94bd060b-368a-4876-a7fa-0c1ef1c434ac.png)




COBYLA Method

![image-729](https://user-images.githubusercontent.com/53825204/220870703-c424aa72-fa5a-4ec7-a792-44391e161ff3.png)


![image-730](https://user-images.githubusercontent.com/53825204/220870728-dd8c061b-c1a4-475e-b228-e50c5a2bb568.png)




# **4. References**

[1] SCHMIT LA, FARSHI B. Some Approximation Concepts for Structural Synthesis. AIAA J 1974;12:692–9. https://doi.org/10.2514/3.49321.