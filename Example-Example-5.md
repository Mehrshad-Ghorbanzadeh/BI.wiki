# **Example 5**

[0. Example 5](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-5/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-5#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-5#2-prepare-for-form-analysis)

[3. Prepare for FOTM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-5#3-prepare-for-fotm-analysis)

[4. Prepare for Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-5#4-prepare-for-sampling-analysis)

[5. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-5#5-prepare-for-optimization-analysis)

[6. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-5#6-references)

# **0. Example 5**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-384](https://user-images.githubusercontent.com/53825204/220698763-cef9cf72-a4fb-4fa3-9654-5887c04fa480.png)



Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.

![image-385](https://user-images.githubusercontent.com/53825204/220699087-1445fe53-b8fd-422d-8db6-c7b763ea3ded.png)



The probability density function for random variables is in accordance with Eq. (2).

![image-386](https://user-images.githubusercontent.com/53825204/220699197-30031dce-b051-453a-b786-dc814a97dcf8.png)


# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-387](https://user-images.githubusercontent.com/53825204/220699313-e2d7ea83-b251-48c8-9541-ef2debd0bd2c.png)

![image-388](https://user-images.githubusercontent.com/53825204/220699355-b09020a0-ade6-4d5c-95f7-b82d72e76256.png)


![image-389](https://user-images.githubusercontent.com/53825204/220699379-5321beb4-81b7-4541-a3cf-f1b84e59278d.png)

![image-390](https://user-images.githubusercontent.com/53825204/220699429-c8a016fc-27a2-4c58-a81c-291021422ba2.png)

![image-391](https://user-images.githubusercontent.com/53825204/220699460-b79399b3-52d8-43d6-a6fa-8be59f2b3814.png)

![image-391](https://user-images.githubusercontent.com/53825204/220699536-829e563c-b0be-405f-a897-0ca2e996df71.png)

1.2 Generate Correlation Coefficient object: Define > Correlation


![image-392](https://user-images.githubusercontent.com/53825204/220699630-052ba5d3-7e84-4169-836e-ef44bae4ba68.png)


![image-393](https://user-images.githubusercontent.com/53825204/220699656-6d795eeb-8891-40b8-b349-88ace0ad8930.png)


![image-394](https://user-images.githubusercontent.com/53825204/220699691-b9bce861-140a-4d70-9a63-02011caf3cf9.png)


![image-395](https://user-images.githubusercontent.com/53825204/220699714-f36697ea-38b2-4413-8f99-f259f393a202.png)


![image-396](https://user-images.githubusercontent.com/53825204/220699747-a541bd4b-0a1d-48e4-843c-db254196ee1c.png)

![image-397](https://user-images.githubusercontent.com/53825204/220699879-e1baa451-7e28-4999-a0bd-1c4f80dc9f7e.png)


![image-398](https://user-images.githubusercontent.com/53825204/220699970-5b7cb4f9-9eae-4336-bf12-9e7e4a0079b9.png)


![image-399](https://user-images.githubusercontent.com/53825204/220699996-19951d49-0323-4ad2-8918-94c88dcf43aa.png)

![image-400](https://user-images.githubusercontent.com/53825204/220700026-fa7325da-0d45-4421-a709-ba27a4a89647.png)

![image-401](https://user-images.githubusercontent.com/53825204/220700037-d1182a90-5218-43c8-97e9-ee56b02c529e.png)

![image-402](https://user-images.githubusercontent.com/53825204/220700052-6d9c938f-ff51-4e44-b7a1-776f3e43ede4.png)


1.3 Generate Limit State Function object: Define > Limit State Function

![image-403](https://user-images.githubusercontent.com/53825204/220700197-59619e2e-a1f3-4caf-9149-b56ca4b8e3e3.png)


![image-404](https://user-images.githubusercontent.com/53825204/220700215-7b4eeb37-20ae-48d4-b3e2-eb5d3b793325.png)


# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-405](https://user-images.githubusercontent.com/53825204/220700278-d18b1070-36bc-4885-b100-c92dd3ab43dc.png)


![image-406](https://user-images.githubusercontent.com/53825204/220700297-9b9d0207-ab70-4f8e-9fb6-e29147e0471b.png)


2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-407](https://user-images.githubusercontent.com/53825204/220700376-307132d0-6da6-445b-a5ee-7a92d218e676.png)

![image-408](https://user-images.githubusercontent.com/53825204/220700392-badf3c1c-62bc-461e-9b44-e87b7b421474.png)



2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-409](https://user-images.githubusercontent.com/53825204/220700457-6cc9cc88-d399-41ad-bfc9-4138ebcf00c4.png)


![image-410](https://user-images.githubusercontent.com/53825204/220700476-c63be501-4965-4fc1-b7ad-afc4b2ccf46a.png)


2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-411](https://user-images.githubusercontent.com/53825204/220700532-8cf16d9b-af2a-427e-9572-5ed219645de3.png)

![image-412](https://user-images.githubusercontent.com/53825204/220700545-cbe5ea22-8e9b-4c43-a0a0-7e2a1c8af06d.png)



2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.

![image-413](https://user-images.githubusercontent.com/53825204/220700618-b6c840ed-2fec-47c2-9d68-d29f5667dffe.png)


![image-414](https://user-images.githubusercontent.com/53825204/220701416-b4c5e34a-d25b-49bf-983c-2240158a04e7.png)




2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.


![image-415](https://user-images.githubusercontent.com/53825204/220700852-5d36fdf3-6dce-4d16-9756-2b8d69c39395.png)

![image-416](https://user-images.githubusercontent.com/53825204/220700864-973d45fa-51b7-4729-bfa7-f9885f21e3f9.png)



2.7 Generate Output object: Analysis > Output

![image-417](https://user-images.githubusercontent.com/53825204/220701489-6bf0d061-a27b-454f-9126-e2e5628ac236.png)


![image-418](https://user-images.githubusercontent.com/53825204/220701525-215c44a6-5d39-45a9-9250-d03e69d6644e.png)


2.8 Generate FORM Analysis object: Analysis > FORM Analysis

![image-419](https://user-images.githubusercontent.com/53825204/220701642-7dde8501-70b0-4eed-90b0-3467e1336990.png)


![image-420](https://user-images.githubusercontent.com/53825204/220701700-1fc8c196-17a1-4039-a07c-768d492e91fd.png)


2.9 Run this FORM Analysis object.

2.10 Show Plot result:


![image-421](https://user-images.githubusercontent.com/53825204/220701781-2771fa1b-6ee3-4f45-8fdb-ccee9015f156.png)



2.11 Show text result:


![image-422](https://user-images.githubusercontent.com/53825204/220701861-e580b2e7-bcf5-48e4-aac2-352320eccc86.png)


# **3. Prepare for FOTM Analysis**


3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output


![image-423](https://user-images.githubusercontent.com/53825204/220701983-5b18ced6-e4ee-4c22-ac45-593ec7f10d97.png)

![image-424](https://user-images.githubusercontent.com/53825204/220702055-ea83dec9-2880-45c5-a002-b8370b27f5a8.png)




3.3 Generate FOTM Analysis object: Analysis > FOTM Analysis

![image-425](https://user-images.githubusercontent.com/53825204/220702140-0f3ce132-0ca2-48ae-87e8-481dc932cd53.png)


![image-426](https://user-images.githubusercontent.com/53825204/220702173-4a492edb-a834-40f9-93a0-b86c050250d8.png)



3.4 Run this FOTM Analysis object.

3.5 Show Plot result:

![image-427](https://user-images.githubusercontent.com/53825204/220702229-aa03da9b-d45a-4ee8-af7c-407fb47b2c46.png)



3.6 Show text result:


![image-428](https://user-images.githubusercontent.com/53825204/220702287-99486ecb-aab5-463c-869f-7f2ee88fb118.png)




# **4. Prepare for Sampling Analysis**


4.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

4.2 Generate Random Number Generator object: Analysis > Random Number Gen


![image-429](https://user-images.githubusercontent.com/53825204/220702343-f563f455-08a0-4020-89e7-2efbd36bbb5b.png)


![image-430](https://user-images.githubusercontent.com/53825204/220702387-234a0866-aacb-4ae6-b216-b85bb23c82c7.png)


4.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator

![image-431](https://user-images.githubusercontent.com/53825204/220702430-0fa19591-b012-4345-a35a-39937304c507.png)


![image-432](https://user-images.githubusercontent.com/53825204/220702451-120cd209-0e6a-43c8-a9bc-f29ae8242aec.png)


4.4 Generate Output object: Analysis > Output

![image-433](https://user-images.githubusercontent.com/53825204/220702484-682062ed-b048-4ca1-a907-90a731e15cef.png)

![image-434](https://user-images.githubusercontent.com/53825204/220702547-d4e898e5-312b-4af8-9870-7e6441db1d0e.png)



4.5 Generate Sampling Analysis object: Analysis > Sampling Analysis


![image-435](https://user-images.githubusercontent.com/53825204/220702576-8751a7cf-f753-4bde-9f16-1a9e906495e0.png)


![image-436](https://user-images.githubusercontent.com/53825204/220702614-709ca297-e6b9-4677-9924-404a2f813e3f.png)


4.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

4.7 Show Plot result:


![image-437](https://user-images.githubusercontent.com/53825204/220702662-3cbb838a-24c4-4151-94c7-cbfcbc1f8208.png)




4.8 Show text result:

![image-438](https://user-images.githubusercontent.com/53825204/220702723-9795f80d-a6ec-407f-bf90-fafae3447c1a.png)



# **5. Prepare for Optimization Analysis**


5.1 Generate Output object: Analysis > Output


![image-439](https://user-images.githubusercontent.com/53825204/220702768-d8273b87-7bc0-4d20-961a-2b5995e372c2.png)


![image-440](https://user-images.githubusercontent.com/53825204/220702798-1d0f5312-9816-4e37-88ab-432dd8028c0c.png)


5.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method


![image-441](https://user-images.githubusercontent.com/53825204/220702925-2f5fb064-e955-4e32-8a53-b827796b1cd5.png)


![image-442](https://user-images.githubusercontent.com/53825204/220702957-9a26fd21-a276-4627-b2d7-e4421fed9e3c.png)


SLSQP Method

![image-443](https://user-images.githubusercontent.com/53825204/220703001-d6f4f2ee-8728-4e6c-ac96-debe811eb526.png)

![image-444](https://user-images.githubusercontent.com/53825204/220703010-a68c1e09-f9b3-4bc6-b723-266715271b5c.png)


COBYLA Method

![image-445](https://user-images.githubusercontent.com/53825204/220703115-c6d84313-cb6f-4d30-9bab-adeb7cf099d4.png)


![image-446](https://user-images.githubusercontent.com/53825204/220703134-912eab31-bcf8-430b-867a-41b08953570a.png)



5.3 Run this Optimization object.

5.4 Show the Plot and Text result of each method:

TRSQP Method


![image-447](https://user-images.githubusercontent.com/53825204/220703206-769953ef-c1a7-4604-9aa5-daf096cf46a3.png)




SLSQP Method


![image-448](https://user-images.githubusercontent.com/53825204/220703291-6571a59d-f32f-48da-b4a6-6add4088ac34.png)





COBYLA Method

![image-449](https://user-images.githubusercontent.com/53825204/220703334-2cb13ae6-2598-44d1-9fce-ff4001c811a1.png)





# **6. References**

[1] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.