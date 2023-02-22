# **Example 2**

[0. Example 2](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#2-prepare-for-form-analysis)

[3. Prepare for SORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#3-prepare-for-sorm-analysis)

[4. Prepare for FOTM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#4-prepare-for-fotm-analysis)

[5. Prepare for Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#5-prepare-for-sampling-analysis)

[6. Prepare for Histogram Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#6-prepare-for-histogram-sampling-analysis)

[7. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#7-prepare-for-optimization-analysis)

[8. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-2#8-references)

# **0. Example 2**

This example has a linear limit state function in physical space as Eq. (1) [1,2].


![image-164](https://user-images.githubusercontent.com/53825204/220631999-19108e94-9c92-4c30-8782-472706bf1bb0.png)


Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.

![image-165](https://user-images.githubusercontent.com/53825204/220632095-01ea940a-a0d3-4fe0-a2cf-a51e68c8343d.png)


The probability density function for random variables is in accordance with Eq. (2).

![image-166](https://user-images.githubusercontent.com/53825204/220632155-c74f745f-f391-4c43-9ec7-bb3b4870669a.png)


# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-167](https://user-images.githubusercontent.com/53825204/220632265-782bb9d5-2faf-4b8a-b63e-0acb2958a492.png)

![image-168](https://user-images.githubusercontent.com/53825204/220632559-5d5d5ac9-b603-413d-82ac-787f8c29cb1a.png)

![image-169](https://user-images.githubusercontent.com/53825204/220632572-12e03ac2-1436-454e-9b6d-ef661b725f9e.


![image-170](https://user-images.githubusercontent.com/53825204/220632899-7d4c88c5-eaa4-47a0-acbf-3fe878832813.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-171](https://user-images.githubusercontent.com/53825204/220633008-5146523e-b1b7-48d7-a33f-d1f95ea48f21.png)

![image-172](https://user-images.githubusercontent.com/53825204/220633026-1141124b-d0c1-40cc-aca9-3ead882b2978.png)

![image-173](https://user-images.githubusercontent.com/53825204/220633043-c7cbd191-ef85-4459-82b9-be21ffa466b2.png)

![image-174](https://user-images.githubusercontent.com/53825204/220633057-24dbc1fa-c76c-4bb1-8c57-2bf7719c75f5.png)


1.3 Generate Limit State Function object: Define > Limit State Function

![image-175](https://user-images.githubusercontent.com/53825204/220633414-7790b014-5145-4a8f-a8ab-6cadad1c5e10.png)

![image-176](https://user-images.githubusercontent.com/53825204/220633450-2a850bf8-3b10-4bc0-8bc4-c7aea8587672.png)


# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-177](https://user-images.githubusercontent.com/53825204/220642223-feac6e2a-87e1-43a7-9533-86c53e7bf689.png)


![image-178](https://user-images.githubusercontent.com/53825204/220642248-9cdbddf2-5696-4bab-8069-fb907c71bfc6.png)



2.2 Generate Convergence Checker object: Analysis > Convergence Checker


![image-179](https://user-images.githubusercontent.com/53825204/220642281-d8e75978-eccd-4535-be4a-e27fb578f822.png)

![image-180](https://user-images.githubusercontent.com/53825204/220642305-ef8465a2-fc7d-4fe4-8b15-e9982d4c7d18.png)



2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-181](https://user-images.githubusercontent.com/53825204/220642330-7d2d8ea9-4031-4df1-a679-1e14a1a53b21.png)


![image-182](https://user-images.githubusercontent.com/53825204/220642417-05694af9-ca37-4f29-9e93-f55ce9df1116.png)


2.4 Generate Merit Checker object: Analysis > Merit Checker


![image-183](https://user-images.githubusercontent.com/53825204/220642487-633cc349-36a5-43db-bfc5-dad1baaf0a8d.png)

![image-184](https://user-images.githubusercontent.com/53825204/220642510-688e1a1c-1c2e-492d-847d-d0a368e21eac.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.

![image-185](https://user-images.githubusercontent.com/53825204/220642672-fd01ab18-2217-438a-80e0-c80018cb65ff.png)

![image-186](https://user-images.githubusercontent.com/53825204/220642693-19d67da9-d01b-4a62-8019-10ae25e438f5.png)


2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.


![image-187](https://user-images.githubusercontent.com/53825204/220642744-41cd20e4-a2c7-49fd-8aee-cda25fee0593.png)


![image-188](https://user-images.githubusercontent.com/53825204/220642781-7e711fae-a880-4533-8066-0cb86447e01a.png)


2.7 Generate Output object: Analysis > Output


![image-189](https://user-images.githubusercontent.com/53825204/220642824-d13b6448-b89b-4163-b97a-2eb3ad9c6cca.png)

![image-190](https://user-images.githubusercontent.com/53825204/220642853-0d0b0da4-ede8-46df-a0c6-311e26faa244.png)


2.8 Generate FORM Analysis object: Analysis > FORM Analysis

![image-191](https://user-images.githubusercontent.com/53825204/220642892-f3e622df-822b-40ca-8900-6cf830c23154.png)

![image-192](https://user-images.githubusercontent.com/53825204/220642920-320426c8-5106-4447-8c14-0a07f9b578e6.png)



2.9 Run this FORM Analysis object.

2.10 Show Plot result:


![image-193](https://user-images.githubusercontent.com/53825204/220642956-715bc73a-5369-4afd-b66f-3c0827fc413e.png)


2.11 Show text result:

![image-194](https://user-images.githubusercontent.com/53825204/220642990-1a3bbbdb-f0fb-46aa-884b-1e0b9b8713f4.png)



# **3. Prepare for SORM Analysis**

3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output


![image-195](https://user-images.githubusercontent.com/53825204/220643044-479fb2eb-b395-468f-b016-865974a8d846.png)

![image-196](https://user-images.githubusercontent.com/53825204/220643091-7b1ed1e4-0818-4962-954f-ea7d721584a6.png)



3.3 Generate SORM Analysis object: Analysis > SORM Analysis


![image-197](https://user-images.githubusercontent.com/53825204/220643120-4c588156-9122-4039-8ca5-33eda6e1e1a0.png)


![image-198](https://user-images.githubusercontent.com/53825204/220643138-3256f49f-b93e-4ced-b0f3-86204b45407a.png)


3.4 Run this SORM Analysis object.

3.5 Plot result is the same as FORM Analysis

3.6 Show text result: (After FORM Analysis results, there is the SORM Analysis result.)

![image-199](https://user-images.githubusercontent.com/53825204/220643188-340eae70-d86b-4152-a5e3-3c2b9b44d0cc.png)



# **4. Prepare for FOTM Analysis**


4.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

4.2 Generate Output object: Analysis > Output

![image-200](https://user-images.githubusercontent.com/53825204/220643242-f7396e07-d4b0-4984-aa9a-68b238e939a1.png)

![image-201](https://user-images.githubusercontent.com/53825204/220643272-14a443f3-6804-4af0-8c2b-cd3c33858d64.png)


4.3 Generate FOTM Analysis object: Analysis > FOTM Analysis


![image-202](https://user-images.githubusercontent.com/53825204/220643331-fc27d54c-acab-40b6-b284-861494086dd9.png)


![image-203](https://user-images.githubusercontent.com/53825204/220643397-0c8e27ad-4a94-443d-942f-ea4e5412d5a7.png)


4.4 Run this FOTM Analysis object.

4.5 Show Plot result:

![image-204](https://user-images.githubusercontent.com/53825204/220643448-38b5810e-237d-4ddc-8286-87c4797022ac.png)


4.6 Show text result:


![image-205](https://user-images.githubusercontent.com/53825204/220643491-cf8cf8df-d4c8-433d-bbb4-9148cc600982.png)


# **5. Prepare for Sampling Analysis**


5.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

5.2 Generate Random Number Generator object: Analysis > Random Number Gen

![image-206](https://user-images.githubusercontent.com/53825204/220643610-52781d87-ec29-499a-9422-26840f5af7b8.png)

![image-207](https://user-images.githubusercontent.com/53825204/220643633-83b5f4ed-a117-43fb-906b-b1460b9cb5f2.png)


5.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator

![image-208](https://user-images.githubusercontent.com/53825204/220643653-24d5461e-5709-4743-8196-a5c6c44b12cf.png)

![image-209](https://user-images.githubusercontent.com/53825204/220643680-df770ebd-025f-4e1b-bb5b-db15ba83e0c8.png)


5.4 Generate Output object: Analysis > Output


![image-210](https://user-images.githubusercontent.com/53825204/220643710-2e6786a6-1d5d-44e7-9736-85eaa1be9afe.png)

![image-211](https://user-images.githubusercontent.com/53825204/220643732-eeb2f4bc-a395-4675-a381-49e08f1f2c68.png)


5.5 Generate Sampling Analysis object: Analysis > Sampling Analysis


![image-212](https://user-images.githubusercontent.com/53825204/220643744-4f399de5-e9fd-432b-9db5-cdf9d3fd75c2.png)

![image-213](https://user-images.githubusercontent.com/53825204/220643760-e6e0c901-7843-4723-8fa1-12fe52bb2d6a.png)


5.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

5.7 Show Plot result:

![image-214](https://user-images.githubusercontent.com/53825204/220643789-29184d57-af63-4953-9894-da21c94e4300.png)



5.8 Show text result:


![image-215](https://user-images.githubusercontent.com/53825204/220643823-8af06bbe-04cd-4bbc-a2c4-4624b7cd858f.png)


# **6. Prepare for Histogram Sampling Analysis**


6.1 Generate Limit State Function object: Define > Limit State Function

Remove “18” from the first limit state function in Eq. (1).

![image-216](https://user-images.githubusercontent.com/53825204/220643846-ee89f3df-f0db-4135-9e8a-74294a7e829e.png)

![image-217](https://user-images.githubusercontent.com/53825204/220643863-4db2fb6d-a779-42b5-89fb-63d155f1f7f4.png)


6.2 Generate Random Number Generator object: Analysis > Random Number Gen


![image-218](https://user-images.githubusercontent.com/53825204/220643886-f6f1ad6e-185a-40d1-90bf-ae82c3a49702.png)

![image-219](https://user-images.githubusercontent.com/53825204/220643918-5c8242bf-596d-427f-b677-829b919bad29.png)




6.3 Generate Accumulator (Histogram) object: Analysis > Accumulator


![image-220](https://user-images.githubusercontent.com/53825204/220643955-9941096d-0860-4041-a51c-0b464bcc3704.png)

![image-221](https://user-images.githubusercontent.com/53825204/220643977-fdaab5e6-7b60-4ce0-903e-1f5a7d9604dc.png)



6.4 Generate Output object: Analysis > Output

![image-222](https://user-images.githubusercontent.com/53825204/220644012-57453746-f860-4067-b061-9485fae5484c.png)


![image-223](https://user-images.githubusercontent.com/53825204/220644034-5a3eba16-6e09-4a63-bd2b-00a83cab3bf6.png)


6.5 Generate Histogram Sampling Analysis object: Analysis > Hist Sampling Analysis

![image-224](https://user-images.githubusercontent.com/53825204/220644048-783a8004-6f14-4fb3-95ec-90e4e7ed01cf.png)


![image-225](https://user-images.githubusercontent.com/53825204/220644076-487bf3d1-587c-46cf-bbc7-ea9673ae7604.png)


6.6 Run this Histogram Sampling Analysis object.

6.7 Show Plot result:


![image-226](https://user-images.githubusercontent.com/53825204/220644133-c2cd1a0e-e63d-4263-9ba6-7686f39e4c07.png)

6.8 Show text result:


![image-227](https://user-images.githubusercontent.com/53825204/220644184-f14f594c-3fcb-486f-8a12-ff1aac822627.png)


6.9 To determine the probability of failure, using the CDF diagram in the plot, the CDF value is read at 18, which is equal to 0.996972. Given that the negative sign was omitted from the limit state function, the value of the probability of failure is now obtained: using Eq. (3).


![image-228](https://user-images.githubusercontent.com/53825204/220644236-8076e74f-656d-468b-b9e5-c095cc8c643b.png)


The reliability index for this failure probability is determined from Eq. (4).

![image-229](https://user-images.githubusercontent.com/53825204/220644277-cb242beb-b415-40b3-ba66-8c31eadd7743.png)



# **7. Prepare for Optimization Analysis**


7.1 Generate Output object: Analysis > Output

![image-230](https://user-images.githubusercontent.com/53825204/220644332-3137f6af-58a3-48ed-a1b4-ff58b282ff3f.png)


![image-231](https://user-images.githubusercontent.com/53825204/220644427-600106a2-3368-4f5b-86fe-607bd5d2a945.png)



7.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method


![image-232](https://user-images.githubusercontent.com/53825204/220644453-1ae6f6b7-1139-4d18-89b9-29b4f8e1b3e4.png)


![image-233](https://user-images.githubusercontent.com/53825204/220644467-3025a36f-88b4-443a-8fde-52d7610e0247.png)


SLSQP Method


![image-234](https://user-images.githubusercontent.com/53825204/220644500-0ac864a2-040b-46bb-97f7-ec4639dfc05e.png)

![image-235](https://user-images.githubusercontent.com/53825204/220644525-85df844d-4a63-483d-9267-ce6fbcba2a72.png)



COBYLA Method

![image-236](https://user-images.githubusercontent.com/53825204/220644556-094ed0ff-a56e-4512-a3b7-2d3d73fd3ec1.png)

![image-237](https://user-images.githubusercontent.com/53825204/220644578-1fc37672-cb3c-4602-9d72-91cbc627d9e1.png)




7.3 Run this Optimization object.

7.4 Show the Plot and Text result of each method:

TRSQP Method

![image-238](https://user-images.githubusercontent.com/53825204/220644619-43989c0d-fc6d-40cd-a99f-151b71b7664c.png)



SLSQP Method

![image-239](https://user-images.githubusercontent.com/53825204/220644650-51054a2b-0c5a-413f-abd3-85bc8a3b5719.png)




COBYLA Method

![image-240](https://user-images.githubusercontent.com/53825204/220644686-83ab985a-66d8-4d6c-b0ca-79fd22dbbcde.png)


# **8. References**

[1] Piric K. Reliability analysis method based on determination of the performance function’s PDF using the univariate dimension reduction method. Struct Saf 2015;57:18–25. https://doi.org/10.1016/j.strusafe.2015.07.005.

[2] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.