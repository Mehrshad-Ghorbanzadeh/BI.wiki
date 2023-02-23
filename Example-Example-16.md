# **Example 16**

[0. Example 16](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-16/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-16#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-16#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-16#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-16#4-references)

# **0. Example 16**

This example has a linear limit state function in physical space as Eq. (1) [1].



![image-688](https://user-images.githubusercontent.com/53825204/220852977-000af348-aca7-4e61-aa5d-b093348c45bc.png)





Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-689](https://user-images.githubusercontent.com/53825204/220853070-c8ce38c1-115e-4911-a0a4-657ec264c4c2.png)



The probability density function for random variables is in accordance with Eq. (2).



![image-690](https://user-images.githubusercontent.com/53825204/220853088-42e03d0f-7fe2-4536-8834-8aae76fd2d37.png)






# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-691](https://user-images.githubusercontent.com/53825204/220853146-3a04643f-30f9-4d6b-b998-80a149ab9b88.png)


![image-692](https://user-images.githubusercontent.com/53825204/220853181-b01c1a81-077c-4440-9c8e-975a7f0a667a.png)





1.2 Generate Correlation Coefficient object: Define > Correlation



![image-693](https://user-images.githubusercontent.com/53825204/220853206-a396cb18-5c14-4855-a9d6-d1ea12eb7d89.png)




![image-694](https://user-images.githubusercontent.com/53825204/220853238-e137cf79-c26f-4743-88cd-98b3d928957c.png)




1.3 Generate Response object: Define > Response


![image-695](https://user-images.githubusercontent.com/53825204/220853268-6da2b0d9-131b-41e7-9649-f9cb27023e1d.png)



![image-696](https://user-images.githubusercontent.com/53825204/220853280-0f196898-db3b-4c31-9426-12139020eebb.png)






1.4 Generate Limit State Function object: Define > Limit State Function



![image-697](https://user-images.githubusercontent.com/53825204/220853326-4cf7191a-807b-471c-978f-e5e5fa87c444.png)




![image-698](https://user-images.githubusercontent.com/53825204/220853336-a0d922a6-a4cf-4a2c-bc0b-0bba89554571.png)




# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer


![image-699](https://user-images.githubusercontent.com/53825204/220853371-552fe99f-2851-40af-8afa-065f04a525be.png)


![image-700](https://user-images.githubusercontent.com/53825204/220853390-766114e3-6d3d-44b4-86cf-9b1abcc312cf.png)





2.2 Generate Convergence Checker object: Analysis > Convergence Checker


![image-701](https://user-images.githubusercontent.com/53825204/220853430-fa4db264-6e31-4b42-b54d-345c253f7269.png)



![image-702](https://user-images.githubusercontent.com/53825204/220853440-45748661-051e-461a-9c84-2413aca24685.png)







2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher

![image-703](https://user-images.githubusercontent.com/53825204/220853485-cebd9b0b-77de-41fa-a071-23003cb99bf9.png)



![image-704](https://user-images.githubusercontent.com/53825204/220853488-500e5020-8392-4d25-b550-e24e5664c4bb.png)





2.4 Generate Merit Checker object: Analysis > Merit Checker


![image-705](https://user-images.githubusercontent.com/53825204/220853555-0a5e1571-a8fc-4793-8298-1a60169098d7.png)



![image-706](https://user-images.githubusercontent.com/53825204/220853559-ff80d872-dbeb-4e44-9c4f-e698a25ca326.png)




2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.




2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.


![image-607](https://user-images.githubusercontent.com/53825204/220853615-1fb3b4f4-20c4-4a1c-8b73-d8875a4afc43.png)



![image-608](https://user-images.githubusercontent.com/53825204/220853626-c4978c27-0eaf-4123-8076-b33ba6e0f08f.png)



2.7 Generate Output object: Analysis > Output

![image-609](https://user-images.githubusercontent.com/53825204/220853692-2d18f9d5-8c64-4f3f-8f68-9b42bf35719d.png)

![image-610](https://user-images.githubusercontent.com/53825204/220853716-a0ec7904-7646-42d6-818b-4a6df53dbff1.png)




2.8 Generate FORM Analysis object: Analysis > FORM Analysis 

![image-611](https://user-images.githubusercontent.com/53825204/220853741-2ee506ee-c464-4337-be22-f2da9cd1ae23.png)


![image-612](https://user-images.githubusercontent.com/53825204/220853761-7cb7341a-e310-4966-851b-523f6c5e910f.png)


2.9 Run this FORM Analysis object.


2.10 Show Plot result:


![image-613](https://user-images.githubusercontent.com/53825204/220853788-e2540e92-2e68-419d-bd50-3703c2e4846d.png)


2.11 Show text result:


![image-614](https://user-images.githubusercontent.com/53825204/220853823-e8487fb7-6be2-4f98-a1ae-34857eae8873.png)


# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output


![image-615](https://user-images.githubusercontent.com/53825204/220853842-30690f49-9437-4bcf-a8ca-2fd9fb5340aa.png)


![image-616](https://user-images.githubusercontent.com/53825204/220853862-9c53bba0-4037-4a6c-a3db-93cd51735bec.png)


3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method

![image-617](https://user-images.githubusercontent.com/53825204/220853890-bc00b889-e4cf-48c9-acdb-e63bb0816e8e.png)


![image-618](https://user-images.githubusercontent.com/53825204/220853908-bc79a1e9-929a-4f0b-b25e-a759795e062b.png)


SLSQP Method

![image-619](https://user-images.githubusercontent.com/53825204/220853948-4a76c067-175e-4307-8e92-289ada410433.png)


![image-620](https://user-images.githubusercontent.com/53825204/220853954-80aff336-0286-4304-8323-34d364e1d467.png)



COBYLA Method


![image-621](https://user-images.githubusercontent.com/53825204/220853993-d5321a72-4dbe-4fe2-abc8-879d7c480dc4.png)

![image-622](https://user-images.githubusercontent.com/53825204/220854000-999cf878-7307-4772-a4a6-5801db5d91fd.png)




3.3 Run this Optimization object.

3.4 Show the Plot and Text result of each method:


TRSQP Method

![image-623](https://user-images.githubusercontent.com/53825204/220854037-30607e19-01c4-41d5-9224-4d1d4bb6ec49.png)

![image-624](https://user-images.githubusercontent.com/53825204/220854061-15f8efdf-30ea-455b-bffb-74bbb77dadbd.png)




SLSQP Method


![image-625](https://user-images.githubusercontent.com/53825204/220854085-59115430-3f88-4710-aa45-502a4568eee4.png)


![image-626](https://user-images.githubusercontent.com/53825204/220854094-171550c1-9d0c-4814-bcca-e782be06ff49.png)



COBYLA Method


![image-627](https://user-images.githubusercontent.com/53825204/220854115-e5d78598-e6cc-4e70-9c30-80faaa12672d.png)


![image-628](https://user-images.githubusercontent.com/53825204/220854128-31ecd0b5-e58c-4e1a-8355-a3d61640616f.png)



# **4. References**

[1] SCHMIT LA, FARSHI B. Some Approximation Concepts for Structural Synthesis. AIAA J 1974;12:692–9. https://doi.org/10.2514/3.49321.