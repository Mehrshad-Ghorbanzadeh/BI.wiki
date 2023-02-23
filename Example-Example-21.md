# **Example 21**

[0. Example 21](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-21/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-21#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-21#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-21#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-21#4-references)

# **0. Example 21**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-867](https://user-images.githubusercontent.com/53825204/220892970-c3f740eb-0513-424c-aa08-d2873c7689c9.png)



Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-868](https://user-images.githubusercontent.com/53825204/220893000-2bae93c8-2931-4a7e-83bf-ab73acc5d1c6.png)




The probability density function for random variables is in accordance with Eq. (2).


![image-869](https://user-images.githubusercontent.com/53825204/220893035-bc94cd16-d4b0-46fe-bbe0-1aec67a16906.png)







# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-870](https://user-images.githubusercontent.com/53825204/220893072-6c347fdb-336d-4800-b58d-755370a1c8ac.png)


![image-871](https://user-images.githubusercontent.com/53825204/220893080-6f80f014-a873-4309-a1bd-6c7cbc781b88.png)

![image-872](https://user-images.githubusercontent.com/53825204/220893095-eb48f91f-cc28-402a-8193-428fcfbc7f7f.png)

![image-873](https://user-images.githubusercontent.com/53825204/220893108-ace6291d-7a34-461e-a063-30970e13c05e.png)

![image-874](https://user-images.githubusercontent.com/53825204/220893124-96a66f04-0702-4653-b21c-c466f098f80f.png)


![image-875](https://user-images.githubusercontent.com/53825204/220893132-be987184-8154-43fd-afb3-9a7626c0941a.png)



![image-876](https://user-images.githubusercontent.com/53825204/220893150-f636251c-e8da-4218-b152-0cb57f432d50.png)



1.2 Generate Model object: Define > Model



![image-877](https://user-images.githubusercontent.com/53825204/220893236-5611a99f-9f46-4218-aec5-f17f9365b3dc.png)


![image-878](https://user-images.githubusercontent.com/53825204/220893246-bd5ad778-ca68-43dc-bcae-1f276a5bc488.png)



# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer


![image-879](https://user-images.githubusercontent.com/53825204/220893277-c1109e22-f569-4dc6-9126-8fdfb3569655.png)


![image-880](https://user-images.githubusercontent.com/53825204/220893292-be3432f6-bac1-4f10-9cc0-4a9e4df5fa7b.png)




2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-881](https://user-images.githubusercontent.com/53825204/220893353-5575f7f3-63ba-4367-b399-0179ea248b78.png)




![image-882](https://user-images.githubusercontent.com/53825204/220893370-9bb9cad0-3f66-4670-a69a-4eb13b32eec2.png)



2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher

![image-883](https://user-images.githubusercontent.com/53825204/220893419-a7cc73b5-5f68-4b21-aff8-1f12e41e130e.png)



![image-884](https://user-images.githubusercontent.com/53825204/220893451-ce009fe4-6868-4c7a-a7c5-68aa179581b7.png)




2.4 Generate Merit Checker object: Analysis > Merit Checker


![image-885](https://user-images.githubusercontent.com/53825204/220893506-d3039a14-11c8-44ce-9aaa-13578da4f0ec.png)



![image-886](https://user-images.githubusercontent.com/53825204/220893526-30a39fe8-7c44-4e72-8c6e-337fba6ed8c3.png)




2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.


![image-887](https://user-images.githubusercontent.com/53825204/220893588-e070bfe7-5a9d-4950-8a59-f4bd58b4439d.png)



![image-888](https://user-images.githubusercontent.com/53825204/220893607-35ac8dea-2009-4a59-9cd7-a7a850a465b9.png)




2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-889](https://user-images.githubusercontent.com/53825204/220893751-74439710-7adf-42d9-9ed6-a1275d1d196d.png)


![image-890](https://user-images.githubusercontent.com/53825204/220893763-6fba1d10-65ce-47dd-9993-394b2c3bf4bd.png)




2.7 Generate Output object: Analysis > Output


![image-891](https://user-images.githubusercontent.com/53825204/220905146-2edffb30-85f3-43b6-a4be-bc281bb8d86f.png)


![image-892](https://user-images.githubusercontent.com/53825204/220905221-31062545-88db-45e5-b3eb-e2c0b5607852.png)



2.8 Generate FORM Analysis object: Analysis > FORM Analysis 


![image-893](https://user-images.githubusercontent.com/53825204/220905250-82c90518-d375-46ac-9f46-8f7be63c1cd5.png)



![image-894](https://user-images.githubusercontent.com/53825204/220905267-4f200db6-c38c-4d05-bea6-893c152bed70.png)





2.9 Run this FORM Analysis object.


2.10 Show Plot result:



![image-895](https://user-images.githubusercontent.com/53825204/220905315-5d0da6c8-8704-49fb-bb96-791c0d56bcf0.png)




2.11 Show text result:

![image-896](https://user-images.githubusercontent.com/53825204/220905334-625af304-8438-454e-b6a5-83ef79bc492f.png)



# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output


![image-897](https://user-images.githubusercontent.com/53825204/220905383-331a2548-8df2-4490-b27d-18390c74b3ac.png)



![image-898](https://user-images.githubusercontent.com/53825204/220905402-8ffb3c72-0912-47b2-b8d6-053a657ce818.png)




3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method


![image-899](https://user-images.githubusercontent.com/53825204/220905443-97ee3051-598b-4a43-9228-5e5e404bf738.png)



![image-900](https://user-images.githubusercontent.com/53825204/220905462-66b02e0c-af3c-4a36-9d27-213aaecd004a.png)




SLSQP Method

![image-901](https://user-images.githubusercontent.com/53825204/220905503-15cd84fe-9090-4a2b-8485-c2987c2c413b.png)


![image-902](https://user-images.githubusercontent.com/53825204/220905526-ac0590aa-6bf8-47c9-9d51-6ebee86f8094.png)



COBYLA Method

![image-903](https://user-images.githubusercontent.com/53825204/220905570-025d1678-c0e8-4066-a62d-8708bbecb79a.png)

![image-904](https://user-images.githubusercontent.com/53825204/220905579-46a2ad88-9ec9-44aa-9ef6-086518c74274.png)





3.3 Run this Optimization object.

3.4 Show the Plot and Text result of each method:


TRSQP Method

![image-905](https://user-images.githubusercontent.com/53825204/220905613-8f4b1c3a-9280-40b0-bd04-7c1d2b4ac124.png)



![image-906](https://user-images.githubusercontent.com/53825204/220905634-9d399f2f-acac-47fe-acf0-cf656e9cfb61.png)



SLSQP Method


![image-907](https://user-images.githubusercontent.com/53825204/220905705-2f004fc8-6dd0-4ce3-ab8a-14361737db9a.png)


![image-908](https://user-images.githubusercontent.com/53825204/220905718-f0fde288-826e-4d65-a754-58690d0ae6d5.png)




COBYLA Method


![image-909](https://user-images.githubusercontent.com/53825204/220905769-02cefbf0-35b9-4278-a393-be08cf12d1e1.png)


![image-910](https://user-images.githubusercontent.com/53825204/220905785-f1c915a1-65cf-4758-a198-90fc6d198903.png)



# **4. References**

[1] Liu PL, Der Kiureghian A. Optimization algorithms for structural reliability. Struct Saf 1991;9:161–77. https://doi.org/10.1016/0167-4730(91)90041-7.