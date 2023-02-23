# **Example 23**

[0. Example 23](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-23/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-23#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Fast Integration Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-23#2-Prepare-for-Fast-Integration-Analysis)

[3. Prepare for Poisson Point Process Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-23#3-Prepare-for-Poisson-Point-Process-Analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-23#4-references)

# **0. Example 23**

This example has a limit state function in physical space as Eq. (1) [1].


![image-955](https://user-images.githubusercontent.com/53825204/220907687-6e444bab-4526-44ec-8928-96d6bdcdc21d.png)



# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable



![image-956](https://user-images.githubusercontent.com/53825204/220907738-5f78e227-bc3d-4723-85d9-3aca5fc3e8b1.png)


![image-957](https://user-images.githubusercontent.com/53825204/220907766-7962d4c8-a368-46f5-b818-1216213727ee.png)


![image-958](https://user-images.githubusercontent.com/53825204/220907776-4b4044ab-823d-469a-ab3b-95ee744532ac.png)

![image-959](https://user-images.githubusercontent.com/53825204/220907800-da51add5-16aa-49fc-a9ae-82c645366c19.png)


![image-960](https://user-images.githubusercontent.com/53825204/220907808-793d2297-4619-4e69-a11f-4b350786ca34.png)


![image-961](https://user-images.githubusercontent.com/53825204/220907843-171e51fd-dce2-4bfa-bf9e-08a653231f9f.png)


![image-962](https://user-images.githubusercontent.com/53825204/220907851-073796c4-4ce7-4d7d-846a-2c64da3ce2fc.png)


![image-963](https://user-images.githubusercontent.com/53825204/220907869-344e4499-353c-47cb-a293-cecc135a2f83.png)





1.2 Generate Model object: Define > Model


![image-964](https://user-images.githubusercontent.com/53825204/220907997-ea8ba7b5-db89-44be-b6e1-1084e243536b.png)



![image-965](https://user-images.githubusercontent.com/53825204/220908003-930c56a4-f255-4956-8aa0-0d1925436f1e.png)




1.3 Generate Response object: Define > Response

![image-966](https://user-images.githubusercontent.com/53825204/220908134-279acb04-c7c3-4a2e-aba0-a01dc4aa4b6f.png)


![image-967](https://user-images.githubusercontent.com/53825204/220908152-207b1fea-5169-4d37-912b-dd66037099a3.png)




1.4 Generate Landa Function object: Define > Landa Function


![image-968](https://user-images.githubusercontent.com/53825204/220908227-f576e553-8d6e-49b4-bdc6-880a377c8c0e.png)



![image-969](https://user-images.githubusercontent.com/53825204/220908259-fae150a0-43ab-48a1-91d0-44f33010373c.png)



1.5 Generate Limit State Function object: Define > Limit State Function

![image-970](https://user-images.githubusercontent.com/53825204/220908310-dbd8d2b5-25f6-4223-8399-ae17c2390b61.png)


![image-971](https://user-images.githubusercontent.com/53825204/220908321-4e7104be-b676-4b3f-8bb2-0e714b0c3343.png)






1.6 Generate Nataf Transformation object: Analysis > Transformer



![image-972](https://user-images.githubusercontent.com/53825204/220908362-0766bcb8-866f-4d03-84d2-41200884c77e.png)



![image-973](https://user-images.githubusercontent.com/53825204/220908367-a3bbf19d-3fd7-49b5-bf92-e1e3dcd55234.png)




1.7 Generate Convergence Checker object: Analysis > Convergence Checker


![image-974](https://user-images.githubusercontent.com/53825204/220908419-32beae47-f8a6-417f-83d8-8923c6af7361.png)



![image-975](https://user-images.githubusercontent.com/53825204/220908433-45303125-5a55-47b2-9716-5f40beb8d342.png)




1.8 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-976](https://user-images.githubusercontent.com/53825204/220908478-8494385b-814e-454d-8c21-e42bfffb58ca.png)

![image-977](https://user-images.githubusercontent.com/53825204/220908488-946e696a-c67c-4dbc-9b47-13f64d807510.png)





1.9 Generate Merit Checker object: Analysis > Merit Checker


![image-978](https://user-images.githubusercontent.com/53825204/220908532-f5648d2c-eba3-4cbe-b0b3-54ffa7f8e8fb.png)


![image-979](https://user-images.githubusercontent.com/53825204/220908544-2060f274-5e98-4268-961a-0d913ac9e3cd.png)





1.10 Generate Step Size Searcher object: Analysis > Step Size Searcher




In this part, you need to insert the name of the previous object, which is created in step 1.9.


![image-980](https://user-images.githubusercontent.com/53825204/220908632-9ab95fa5-f5f6-4faa-b2c1-f8dfca134ea7.png)




![image-981](https://user-images.githubusercontent.com/53825204/220908638-33629fb8-d4ce-405e-aa4f-02f0ec6ee6cc.png)



1.11 Generate Solver object: Analysis > Solver



In this part, you need to insert the names of previous objects, which are created in steps 1.6, 1.7, 1.8, and 1.10.


![image-982](https://user-images.githubusercontent.com/53825204/220908682-6d1ba107-33a2-4e37-88b1-32be37e24ad4.png)


![image-983](https://user-images.githubusercontent.com/53825204/220908688-2ae0afd1-99eb-4a5f-a06b-d6a41bea3292.png)




1.12 Generate Output object: Analysis > Output

![image-984](https://user-images.githubusercontent.com/53825204/220908750-8d58dccf-461e-4c6a-b2bc-e6ac9bb8c7f7.png)


![image-985](https://user-images.githubusercontent.com/53825204/220908755-6ccb51f7-d175-49c4-8b76-8676af2d96b5.png)







1.13 Generate FORM Analysis object: Analysis > FORM Analysis


![image-986](https://user-images.githubusercontent.com/53825204/220908838-ef16f181-1be6-435e-bc79-ab29bb19e48b.png)



![image-987](https://user-images.githubusercontent.com/53825204/220908860-bec6ebd0-66e8-4ccf-9bd3-83cf6b7db587.png)




# **2. Prepare for Fast Integration Analysis**


2.1 Generate Output object: Analysis > Output


![image-988](https://user-images.githubusercontent.com/53825204/220908931-166efbe5-e6ac-4d18-9bed-603abda913a5.png)



![image-989](https://user-images.githubusercontent.com/53825204/220908973-d500dad7-e650-4631-aa4c-a6d16f3749b0.png)





2.2 Generate Fast Integration Analysis object: Analysis > Fast Integration


![image-990](https://user-images.githubusercontent.com/53825204/220927490-260c85c2-ffd4-4702-bf83-24a0b207ab96.png)



![image-991](https://user-images.githubusercontent.com/53825204/220927537-d01873f0-de7b-4ab3-bf10-a11497401203.png)



2.3 Show the Plot and Text result of each method:


![image-992](https://user-images.githubusercontent.com/53825204/220927587-3bfdfb8d-50a8-4ee8-ba77-4d349aaeb215.png)

![image-993](https://user-images.githubusercontent.com/53825204/220927663-15287f64-bb67-474a-bec5-90b2b835aa02.png)



# **3. Prepare for Poisson Point Process Analysis**

3.1 Generate Output object: Analysis > Output

![image-994](https://user-images.githubusercontent.com/53825204/220927757-371b38db-9109-464d-8d2b-629c90083924.png)

![image-995](https://user-images.githubusercontent.com/53825204/220927775-bb3c8a6c-1483-4d20-ab2f-87ea4e9ef038.png)



3.2 Generate Random Number Generator object: Analysis > Random Number Gen


![image-996](https://user-images.githubusercontent.com/53825204/220927860-d4dd7a2c-6fbc-4920-87bd-32480cdf477f.png)



![image-997](https://user-images.githubusercontent.com/53825204/220927879-ac213393-7e1b-45b4-92d0-4ed3497f02a8.png)



3.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator

![image-998](https://user-images.githubusercontent.com/53825204/220927940-1ab434e1-5fc9-49be-9f47-ada2b3daf7d2.png)


![image-999](https://user-images.githubusercontent.com/53825204/220927948-77d2b2d9-8d53-4009-a4fb-246ae4af9a4c.png)



3.4 Generate Output object: Analysis > Poisson Point Process

![image-1000](https://user-images.githubusercontent.com/53825204/220927993-103adb12-10a0-44be-9051-426a0f49edd9.png)



![image-1001](https://user-images.githubusercontent.com/53825204/220928006-69afbe5c-7026-4951-b122-0d58234109df.png)




3.5 Show the Plot and Text result of each method:


![image-1002](https://user-images.githubusercontent.com/53825204/220928248-6e2ba3d9-db30-40c5-b279-d67a6f3d5893.png)


![image-1003](https://user-images.githubusercontent.com/53825204/220928284-90ad1fe6-2dd9-4e05-bcf1-d8648200c429.png)



# **4. References**

[1] Lu ZH, Leng Y, Dong Y, Cai CH, Zhao YG. Fast integration algorithms for time-dependent structural reliability analysis considering correlated random variables. Struct Saf 2019;78:23–32. https://doi.org/10.1016/j.strusafe.2018.12.001.