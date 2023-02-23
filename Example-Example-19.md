# **Example 19**

[0. Example 19](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-19/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-19#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-19#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-19#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-19#4-references)

# **0. Example 19**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-731](https://user-images.githubusercontent.com/53825204/220871029-17074092-0ec7-4693-ae1f-b5e777e8a9d6.png)






Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-732](https://user-images.githubusercontent.com/53825204/220871067-ef060863-23ee-43e1-ae4f-bc9597adc2a8.png)



The probability density function for random variables is in accordance with Eq. (2).



![image-733](https://user-images.githubusercontent.com/53825204/220871101-7b34571c-1d3a-4c2c-8a9b-b380b527fa5d.png)






# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-734](https://user-images.githubusercontent.com/53825204/220871142-346c386a-f176-43a1-908c-04c0ad461efb.png)

![image-735](https://user-images.githubusercontent.com/53825204/220871191-1ed8cb7b-21a5-496b-85b8-498d2b5cd755.png)



![image-736](https://user-images.githubusercontent.com/53825204/220871206-93d89420-d110-4b6d-9dc0-8012c6325691.png)

![image-737](https://user-images.githubusercontent.com/53825204/220871245-a4ee7ba6-f6f1-4b98-9cff-f8db7b2f76c3.png)


![image-738](https://user-images.githubusercontent.com/53825204/220871257-f3b99ad4-1d33-42ec-8485-4caa29813c1d.png)

![image-739](https://user-images.githubusercontent.com/53825204/220871296-2aa44516-c685-43b8-b609-51fa6e5aeb4c.png)

![image-740](https://user-images.githubusercontent.com/53825204/220871314-00a42a2b-2857-481d-9b0a-d5dad0adc328.png)

![image-741](https://user-images.githubusercontent.com/53825204/220871376-5360f0e2-de0c-4b5e-89ab-139cc886c55a.png)


![image-742](https://user-images.githubusercontent.com/53825204/220871392-2d638e77-a76e-4739-9fe1-99f701d415d2.png)


![image-743](https://user-images.githubusercontent.com/53825204/220871439-5ab95a25-4ebd-451f-b251-66f7707156e4.png)



![image-744](https://user-images.githubusercontent.com/53825204/220871456-a9accdde-9439-4f9a-ae4d-66ef94233d64.png)


![image-745](https://user-images.githubusercontent.com/53825204/220871489-38ad6522-ebbf-45bb-8532-0effcbe4c3ed.png)



![image-746](https://user-images.githubusercontent.com/53825204/220871526-072ed889-cd2c-461e-9b0e-aebdb26f1f04.png)


![image-747](https://user-images.githubusercontent.com/53825204/220871629-215eec88-90f7-451a-91e8-028e05732095.png)


![image-748](https://user-images.githubusercontent.com/53825204/220871661-8bbaabd3-9cb5-49a7-bc1d-d644873bef63.png)

![image-749](https://user-images.githubusercontent.com/53825204/220871720-e3e8e8ee-3361-4581-81ef-a9f9a02be162.png)

![image-780](https://user-images.githubusercontent.com/53825204/220871742-425cb179-6f04-4f38-9620-4429494dd618.png)




1.2 Generate Model object: Define > Model

![image-781](https://user-images.githubusercontent.com/53825204/220871894-b61b5720-aa99-45f3-909a-169491d8346a.png)



![image-782](https://user-images.githubusercontent.com/53825204/220871929-6d380440-313f-4d96-9be3-c150245c1508.png)




1.3 Generate Response object: Define > Response


![image-783](https://user-images.githubusercontent.com/53825204/220871979-4031900c-d30b-46d8-9e5c-f1f6715e9435.png)



![image-784](https://user-images.githubusercontent.com/53825204/220872015-408b2679-0961-45e3-9fce-44e1166edb41.png)



1.4 Generate Limit State Function object: Define > Limit State Function


![image-785](https://user-images.githubusercontent.com/53825204/220872036-d8c38983-4f50-449f-9062-bf329dd0b0c0.png)


![image-786](https://user-images.githubusercontent.com/53825204/220872053-18b44e63-9fbd-4ed0-97f3-eca8637738f0.png)



# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer


![image-787](https://user-images.githubusercontent.com/53825204/220872106-6cd4ad65-32cc-4d31-9d16-aeb4e688effe.png)


![image-788](https://user-images.githubusercontent.com/53825204/220872139-82a4abf0-4fb7-4c08-b8bd-7150fe84f177.png)


2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-789](https://user-images.githubusercontent.com/53825204/220872176-4575422f-b4df-482a-9def-09e2652a9f4a.png)


![image-790](https://user-images.githubusercontent.com/53825204/220872186-77d5b8d6-3582-4b12-8e7d-ccbe5c765bf6.png)





2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-791](https://user-images.githubusercontent.com/53825204/220872246-ae450a14-dfde-4cf4-b672-e01d6be826c8.png)


![image-792](https://user-images.githubusercontent.com/53825204/220872271-40f2aae6-dc91-4f9c-b080-7c8e3c46082a.png)





2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-793](https://user-images.githubusercontent.com/53825204/220872298-774cf8e8-ea63-4bb6-a212-4b1d458e4872.png)







2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.




2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.





2.7 Generate Output object: Analysis > Output






2.8 Generate FORM Analysis object: Analysis > FORM Analysis 




2.9 Run this FORM Analysis object.


2.10 Show Plot result:




2.11 Show text result:




# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output






3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method




SLSQP Method




COBYLA Method




3.3 Run this Optimization object.

3.4 Show the Plot and Text result of each method:


TRSQP Method




SLSQP Method





COBYLA Method







# **4. References**

[1] SCHMIT LA, FARSHI B. Some Approximation Concepts for Structural Synthesis. AIAA J 1974;12:692–9. https://doi.org/10.2514/3.49321.