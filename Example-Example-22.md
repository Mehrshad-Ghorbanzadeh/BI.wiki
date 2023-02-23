# **Example 22**

[0. Example 22](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-22/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-22#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for Fast Integration Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-22#2-Prepare-for-Fast-Integration-Analysis)

[3. Prepare for Poisson Point Process Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-22#3-Prepare-for-Poisson-Point-Process-Analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-22#4-references)

# **0. Example 22**

This example has a limit state function in physical space as Eq. (1) [1].



![image-911](https://user-images.githubusercontent.com/53825204/220905925-e81b0c6b-dc31-41c8-8cd8-336bef020354.png)



# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-912](https://user-images.githubusercontent.com/53825204/220905967-9fc2e2b2-6570-4f8a-88a1-fd869c0bce6d.png)

![image-913](https://user-images.githubusercontent.com/53825204/220905984-0dab2479-ade6-4ce8-858e-5f9b07a6087b.png)


![image-914](https://user-images.githubusercontent.com/53825204/220905998-0ad9d31d-ec09-45ee-ab5d-11ef4ab73db5.png)



1.2 Generate Time Function object: Define > Time Function


![image-915](https://user-images.githubusercontent.com/53825204/220906053-1976f251-cde4-466a-9d25-2dbfe4cff17a.png)



![image-916](https://user-images.githubusercontent.com/53825204/220906074-d884e92b-a56c-4a4f-b6ca-844a27649249.png)




1.3 Generate Landa Function object: Define > Landa Function


![image-917](https://user-images.githubusercontent.com/53825204/220906111-31ea75bb-a047-48ad-a2de-8536d06ef3c0.png)


![image-918](https://user-images.githubusercontent.com/53825204/220906128-c38208ef-03a6-4324-ac5b-72116f773ade.png)




1.4 Generate Limit State Function object: Define > Limit State Function


![image-919](https://user-images.githubusercontent.com/53825204/220906175-08018093-4f55-4be5-9887-bfee26017c6e.png)


![image-920](https://user-images.githubusercontent.com/53825204/220906189-e1b67e47-5560-47e3-8b9e-b4fe72521892.png)



1.5 Generate Nataf Transformation object: Analysis > Transformer

![image-921](https://user-images.githubusercontent.com/53825204/220906243-18665013-5375-4b90-ab23-c954f2c036b2.png)


![image-922](https://user-images.githubusercontent.com/53825204/220906260-8c3e45be-e851-49ae-82bc-886023a15120.png)



1.6 Generate Convergence Checker object: Analysis > Convergence Checker

![image-923](https://user-images.githubusercontent.com/53825204/220906297-886cdb44-4588-45b9-840b-62d6b6eea952.png)


![image-924](https://user-images.githubusercontent.com/53825204/220906314-05c1860c-f570-4ab3-b33c-ebec24759d7e.png)




1.7 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-925](https://user-images.githubusercontent.com/53825204/220906362-f02f5b54-40f0-43be-b2b8-90fae29cb068.png)



![image-926](https://user-images.githubusercontent.com/53825204/220906394-7165c208-8423-498f-8c25-7a58945a01f7.png)



1.8 Generate Merit Checker object: Analysis > Merit Checker


![image-927](https://user-images.githubusercontent.com/53825204/220906457-e88c82f8-69b1-4e7e-b24f-0ff1dc7511e7.png)



![image-928](https://user-images.githubusercontent.com/53825204/220906486-b4d37940-f361-48d2-8c42-27953520a1e4.png)


1.9 Generate Step Size Searcher object: Analysis > Step Size Searcher



![image-929](https://user-images.githubusercontent.com/53825204/220906592-238fe667-c16a-4627-a65c-0225dc3f2338.png)


![image-930](https://user-images.githubusercontent.com/53825204/220906607-c9c2b251-1bd2-433b-92ec-47d481fe24f8.png)




In this part, you need to insert the name of the previous object, which is created in step 1.8.

![image-931](https://user-images.githubusercontent.com/53825204/220906715-a74ef459-a264-41bd-8cf1-6853efeba789.png)


![image-932](https://user-images.githubusercontent.com/53825204/220906721-eec99b43-92da-44c8-aa62-accc38cb5a22.png)




1.10 Generate Solver object: Analysis > Solver



In this part, you need to insert the names of previous objects, which are created in steps 1.5, 1.6, 1.7, and 1.9.



![image-933](https://user-images.githubusercontent.com/53825204/220906792-d1b3d8c1-a601-4cea-bc87-b7311be28887.png)


![image-934](https://user-images.githubusercontent.com/53825204/220906797-6c93fdc1-af6b-47db-880d-7bb2ccd466ba.png)




1.11 Generate Output object: Analysis > Output

![image-935](https://user-images.githubusercontent.com/53825204/220906844-5ca0f9dd-c6e3-4d62-a498-ab15783182fb.png)


![image-936](https://user-images.githubusercontent.com/53825204/220906854-e02dd46b-455c-461b-8fcb-0f79a70da82a.png)



1.12 Generate FORM Analysis object: Analysis > FORM Analysis


![image-937](https://user-images.githubusercontent.com/53825204/220906889-f56c4294-91f3-400c-a1f0-b2c342bd77f7.png)



![image-938](https://user-images.githubusercontent.com/53825204/220906907-ba3edabd-4c2e-4a20-8e4a-3876f386b0d8.png)



# **2. Prepare for Fast Integration Analysis**


2.1 Generate Output object: Analysis > Output




![image-939](https://user-images.githubusercontent.com/53825204/220906977-f2032587-7b5d-4ff4-a5df-96bb675f84ad.png)


![image-940](https://user-images.githubusercontent.com/53825204/220906987-997dae70-4153-4527-94f8-33fc818c3108.png)


2.2 Generate Fast Integration Analysis object: Analysis > Fast Integration

![image-941](https://user-images.githubusercontent.com/53825204/220907032-cba8afde-5a1a-4533-9a09-0e00e261333a.png)



![image-942](https://user-images.githubusercontent.com/53825204/220907054-b5917db1-0e86-4551-84a5-0081e2705dfc.png)



2.3 Show the Plot and Text result of each method:

![image-943](https://user-images.githubusercontent.com/53825204/220907100-9b106d84-77b9-44d9-98b8-078aad7691d0.png)



![image-944](https://user-images.githubusercontent.com/53825204/220907122-9bf22adc-171f-4ef2-ab17-51c9cf54ab43.png)




# **3. Prepare for Poisson Point Process Analysis**

3.1 Generate Output object: Analysis > Output



![image-945](https://user-images.githubusercontent.com/53825204/220907198-d3a85a0d-beb8-464d-8090-cc49711a19a4.png)



![image-946](https://user-images.githubusercontent.com/53825204/220907212-c152b3d9-9a29-46d1-9c91-97b448446ef2.png)



3.2 Generate Random Number Generator object: Analysis > Random Number Gen


![image-947](https://user-images.githubusercontent.com/53825204/220907281-050d7fbc-b164-42eb-b29a-329fe87f11ed.png)


![image-948](https://user-images.githubusercontent.com/53825204/220907286-a31e8942-dd39-4672-83e2-f0c13cb902e3.png)



3.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator


![image-949](https://user-images.githubusercontent.com/53825204/220907335-80ac7c54-89d8-49a1-8abe-5ae3028ce5d3.png)

![image-950](https://user-images.githubusercontent.com/53825204/220907344-104f3cfb-3e9a-4502-bc03-075a8946f12c.png)




3.4 Generate Output object: Analysis > Poisson Point Process



![image-951](https://user-images.githubusercontent.com/53825204/220907416-dab27db0-5539-42f2-a244-bac7dff8dea5.png)



![image-952](https://user-images.githubusercontent.com/53825204/220907431-423ca455-3ce2-404b-ba79-13e7d50f50c6.png)



3.5 Show the Plot and Text result of each method:


![image-953](https://user-images.githubusercontent.com/53825204/220907463-e6714110-27c8-4b9f-84c5-680c81c2c0bd.png)



![image-954](https://user-images.githubusercontent.com/53825204/220907489-5eacf491-9510-468a-b122-ff94d926b308.png)



# **4. References**

[1] Lu ZH, Leng Y, Dong Y, Cai CH, Zhao YG. Fast integration algorithms for time-dependent structural reliability analysis considering correlated random variables. Struct Saf 2019;78:23–32. https://doi.org/10.1016/j.strusafe.2018.12.001.