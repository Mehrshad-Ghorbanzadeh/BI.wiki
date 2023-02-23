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


![image-793](https://user-images.githubusercontent.com/53825204/220890139-6784524e-2da3-46db-bae0-a48f024b4138.png)

![image-794](https://user-images.githubusercontent.com/53825204/220890169-0b562ba6-74d9-453d-b6b2-c4fb96cdf86a.png)



2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.

![image-795](https://user-images.githubusercontent.com/53825204/220890389-1c9f4250-3404-42a9-a64f-266ce6ad7af9.png)


![image-796](https://user-images.githubusercontent.com/53825204/220890413-c9fb1bfc-19a1-4ff5-a52f-a1405cd88160.png)



2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-797](https://user-images.githubusercontent.com/53825204/220890437-7d2480b2-208d-45c0-9292-14ba96f3c115.png)

![image-798](https://user-images.githubusercontent.com/53825204/220890443-4e2ab9ab-5697-4a47-800e-5924262f37ed.png)



2.7 Generate Output object: Analysis > Output

![image-799](https://user-images.githubusercontent.com/53825204/220890501-c2f9078d-64de-450d-8166-075db6864f38.png)


![image-800](https://user-images.githubusercontent.com/53825204/220890523-6010a796-65c9-4d62-9f2c-b09cba97b62d.png)




2.8 Generate FORM Analysis object: Analysis > FORM Analysis 


![image-801](https://user-images.githubusercontent.com/53825204/220890578-f1ca2e44-d757-4f8e-96b4-dfdcfe7817ed.png)


![image-802](https://user-images.githubusercontent.com/53825204/220890588-83815fa6-9eff-425c-87e8-9cfb1b3515af.png)


2.9 Run this FORM Analysis object.


2.10 Show Plot result:


![image-803](https://user-images.githubusercontent.com/53825204/220890651-c6b5256f-a2a2-47e7-90d7-70903c6db355.png)






2.11 Show text result:


![image-804](https://user-images.githubusercontent.com/53825204/220890700-3c9be60d-1eac-4122-aacd-1790e5b24bc6.png)





# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output

![image-805](https://user-images.githubusercontent.com/53825204/220890725-37d33991-60fe-4145-a86c-166a081f2598.png)


![image-806](https://user-images.githubusercontent.com/53825204/220890736-faf742b8-2d41-4b20-b98d-f4a0d9230dd9.png)



3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method

![image-807](https://user-images.githubusercontent.com/53825204/220890797-4d2e8da1-4748-4c49-a7da-a0657819ba54.png)


![image-808](https://user-images.githubusercontent.com/53825204/220890827-398be8c7-49fd-4806-a6e2-5bab136c5a19.png)





SLSQP Method


![image-809](https://user-images.githubusercontent.com/53825204/220890867-e2464469-53b7-424b-bf33-40ae9011b624.png)


![image-810](https://user-images.githubusercontent.com/53825204/220890879-9fff1723-df34-42e7-9ed6-7316e50d08da.png)





COBYLA Method


![image-811](https://user-images.githubusercontent.com/53825204/220890921-d8bbb0be-6a6f-4e99-b3c1-70368aa38f8f.png)



![image-812](https://user-images.githubusercontent.com/53825204/220890927-b69eaaff-0b06-4f37-b572-156d6971e4a2.png)




3.3 Run this Optimization object.

3.4 Show the Plot and Text result of each method:


TRSQP Method

![image-813](https://user-images.githubusercontent.com/53825204/220890973-fc186c7e-d3e4-496d-a024-6a7835db196f.png)

![image-814](https://user-images.githubusercontent.com/53825204/220890981-d6bcf15b-5745-4bf2-95af-31185aa5dd9b.png)






SLSQP Method

![image-815](https://user-images.githubusercontent.com/53825204/220891030-4fb34358-f74e-4551-a8ec-3fe32cf0fbda.png)



![image-816](https://user-images.githubusercontent.com/53825204/220891041-47ab44f3-8467-40ff-b805-8a3940a91ad5.png)




COBYLA Method

![image-817](https://user-images.githubusercontent.com/53825204/220891078-1e8cd4ff-caf5-48f1-81c2-d6c0dd0db7a8.png)


![image-818](https://user-images.githubusercontent.com/53825204/220891118-f930f8f8-5ade-45b0-9807-c8f066ccc01c.png)



# **4. References**

[1] SCHMIT LA, FARSHI B. Some Approximation Concepts for Structural Synthesis. AIAA J 1974;12:692–9. https://doi.org/10.2514/3.49321.