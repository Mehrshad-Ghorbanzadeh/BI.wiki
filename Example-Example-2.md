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


![image-185](https://user-images.githubusercontent.com/53825204/220631999-19108e94-9c92-4c30-8782-472706bf1bb0.png)


Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.

![image-186](https://user-images.githubusercontent.com/53825204/220632095-01ea940a-a0d3-4fe0-a2cf-a51e68c8343d.png)


The probability density function for random variables is in accordance with Eq. (2).

![image-187](https://user-images.githubusercontent.com/53825204/220632155-c74f745f-f391-4c43-9ec7-bb3b4870669a.png)


# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-188](https://user-images.githubusercontent.com/53825204/220632265-782bb9d5-2faf-4b8a-b63e-0acb2958a492.png)

![image-189](https://user-images.githubusercontent.com/53825204/220632559-5d5d5ac9-b603-413d-82ac-787f8c29cb1a.png)

![image-190](https://user-images.githubusercontent.com/53825204/220632572-12e03ac2-1436-454e-9b6d-ef661b725f9e.


![image-191](https://user-images.githubusercontent.com/53825204/220632899-7d4c88c5-eaa4-47a0-acbf-3fe878832813.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-192](https://user-images.githubusercontent.com/53825204/220633008-5146523e-b1b7-48d7-a33f-d1f95ea48f21.png)

![image-193](https://user-images.githubusercontent.com/53825204/220633026-1141124b-d0c1-40cc-aca9-3ead882b2978.png)

![image-194](https://user-images.githubusercontent.com/53825204/220633043-c7cbd191-ef85-4459-82b9-be21ffa466b2.png)

![image-195](https://user-images.githubusercontent.com/53825204/220633057-24dbc1fa-c76c-4bb1-8c57-2bf7719c75f5.png)


1.3 Generate Limit State Function object: Define > Limit State Function

![image-196](https://user-images.githubusercontent.com/53825204/220633414-7790b014-5145-4a8f-a8ab-6cadad1c5e10.png)

![image-197](https://user-images.githubusercontent.com/53825204/220633450-2a850bf8-3b10-4bc0-8bc4-c7aea8587672.png)


# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-198](https://user-images.githubusercontent.com/53825204/220633484-101ba22c-829a-462e-ab09-d8264a664c47.png)


![image-199](https://user-images.githubusercontent.com/53825204/220633497-9105b773-8bce-4fa1-b2b3-26c62ad76fb3.png)


2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-200](https://user-images.githubusercontent.com/53825204/220633532-1e7db2fc-b124-40df-8ccd-dd317783d94b.png)



2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher

![image-121](https://user-images.githubusercontent.com/53825204/220626443-289ad96d-03d3-44ee-b0c3-dbbfd0921a11.png)

![image-122](https://user-images.githubusercontent.com/53825204/220626453-abe0a91b-c251-444c-84a6-1600e5b09c2b.png)


2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-123](https://user-images.githubusercontent.com/53825204/220626467-afa4ba67-8e5a-46a9-8bbb-c03474826500.png)

![image-124](https://user-images.githubusercontent.com/53825204/220626477-e46969d3-4c8f-4530-8d21-25af6934e16a.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.

![image-125](https://user-images.githubusercontent.com/53825204/220626510-79f3dd44-5e56-43ad-ba0a-bccbd41eecfa.png)

![image-126](https://user-images.githubusercontent.com/53825204/220626519-311310df-2239-46e9-9b8a-1c5dfd11c346.png)


2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-127](https://user-images.githubusercontent.com/53825204/220626604-585f3557-9a83-4ee8-8add-fe77283bbc23.png)

![image-128](https://user-images.githubusercontent.com/53825204/220626624-83b1df11-d2a2-40b1-a5d1-2b5fadba0025.png)


2.7 Generate Output object: Analysis > Output

![image-129](https://user-images.githubusercontent.com/53825204/220626641-2cd9f36e-e403-4895-a373-edff67b50cb3.png)

![image-130](https://user-images.githubusercontent.com/53825204/220626661-9ec248bd-93e0-43d5-8da2-b407a3e87959.png)


2.8 Generate FORM Analysis object: Analysis > FORM Analysis

![image-131](https://user-images.githubusercontent.com/53825204/220626674-63b6b5d9-103b-4892-9917-c9eed6a18cbb.png)

![image-132](https://user-images.githubusercontent.com/53825204/220626683-a265e2e4-af59-4790-bc15-c25f094766ad.png)


2.9 Run this FORM Analysis object.

2.10 Show Plot result:

![image-133](https://user-images.githubusercontent.com/53825204/220626702-d072e2a7-6d52-4c50-bc3e-fd3c7ddbd0a3.png)


2.11 Show text result:

![image-134](https://user-images.githubusercontent.com/53825204/220628976-c5d4e1f2-0cc5-4612-b279-ccfc34e89001.png)


# **3. Prepare for SORM Analysis**

3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output

![image-135](https://user-images.githubusercontent.com/53825204/220626842-0c1bd864-4213-42ad-9faa-acd779467b62.png)

![image-136](https://user-images.githubusercontent.com/53825204/220626857-5f3f8f76-2ba8-4e72-9a3d-76b59769d49c.png)


3.3 Generate SORM Analysis object: Analysis > SORM Analysis

![image-137](https://user-images.githubusercontent.com/53825204/220626880-e5d080eb-94ab-4d02-ac7c-28e58b3578f4.png)

![image-138](https://user-images.githubusercontent.com/53825204/220626895-816ae31a-fcfb-46d4-b064-de6879208e76.png)



3.4 Run this SORM Analysis object.

3.5 Plot result is the same as FORM Analysis

3.6 Show text result: (After FORM Analysis results, there is the SORM Analysis result.)

![image-139](https://user-images.githubusercontent.com/53825204/220626956-6feacf29-557a-436d-8046-98509e3b5020.png)


# **4. Prepare for FOTM Analysis**


4.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

4.2 Generate Output object: Analysis > Output

![image-140](https://user-images.githubusercontent.com/53825204/220626984-6352211a-df61-4501-9633-34f4dc5ff637.png)

![image-141](https://user-images.githubusercontent.com/53825204/220627027-6ff2ace1-6990-48af-8fa8-f33c55e8b9d8.png)

4.3 Generate FOTM Analysis object: Analysis > FOTM Analysis

![image-142](https://user-images.githubusercontent.com/53825204/220627042-07349c6a-90cb-4451-a8bc-379bb0b03136.png)

![image-143](https://user-images.githubusercontent.com/53825204/220627057-4ed2b3b6-fb3d-4c28-8e47-c6bbb2c1b9b5.png)


4.4 Run this FOTM Analysis object.

4.5 Show Plot result:

![image-144](https://user-images.githubusercontent.com/53825204/220627092-f01cf60c-4c0f-44db-8e9c-94f65fd94589.png)


4.6 Show text result:

![image-145-1024x527](https://user-images.githubusercontent.com/53825204/220627108-c6285639-cf30-4dee-80df-384eb3ea212a.png)


# **5. Prepare for Sampling Analysis**


5.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

5.2 Generate Random Number Generator object: Analysis > Random Number Gen

![image-146](https://user-images.githubusercontent.com/53825204/220627154-8c5f7132-ee9f-44b7-8124-d01d390b6d25.png)

![image-147](https://user-images.githubusercontent.com/53825204/220627162-8b897aaf-26cd-4505-ad24-07a7a87e8ddc.png)


5.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator

![image-148](https://user-images.githubusercontent.com/53825204/220627172-c4454fcd-e6f5-4791-94da-60b6b4b9e778.png)

![image-149](https://user-images.githubusercontent.com/53825204/220627193-b4a3f966-6f12-4aef-8015-96c3b86b0111.png)


5.4 Generate Output object: Analysis > Output

![image-150](https://user-images.githubusercontent.com/53825204/220627201-f846f914-0643-4cac-a517-8845f7703d32.png)

![image-151](https://user-images.githubusercontent.com/53825204/220627215-8c8cb096-c77e-4211-a4bb-06441dfd9bcb.png)


5.5 Generate Sampling Analysis object: Analysis > Sampling Analysis

![image-152](https://user-images.githubusercontent.com/53825204/220627229-3150b486-7abe-4dcc-97da-07647dc11901.png)

![image-153](https://user-images.githubusercontent.com/53825204/220627245-9f878cdb-ec64-4ab9-98cc-0e406703463b.png)


5.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

5.7 Show Plot result:

![image-154-1024x527](https://user-images.githubusercontent.com/53825204/220627264-28007633-300f-4976-af56-1a6a5a0a68f0.png)


5.8 Show text result:

![image-155-1024x309](https://user-images.githubusercontent.com/53825204/220627282-7e2b9ee2-a545-47c9-a65e-b203ebd317cc.png)


# **6. Prepare for Histogram Sampling Analysis**


6.1 Generate Limit State Function object: Define > Limit State Function

Remove “18” from the first limit state function in Eq. (1).

![image-156](https://user-images.githubusercontent.com/53825204/220627335-bc14c391-fc53-44eb-b388-356c2f668496.png)

![image-157](https://user-images.githubusercontent.com/53825204/220627352-9469f857-62ad-4be1-be63-e5599ec51313.png)


6.2 Generate Random Number Generator object: Analysis > Random Number Gen

![image-158](https://user-images.githubusercontent.com/53825204/220627367-f5c8da07-dfbe-4dfb-8c8c-4315508b7a97.png)

![image-159](https://user-images.githubusercontent.com/53825204/220627392-a26e1970-0928-4da2-aa2b-88d168494ebf.png)


6.3 Generate Accumulator (Histogram) object: Analysis > Accumulator

![image-160](https://user-images.githubusercontent.com/53825204/220627405-35fe1406-2151-4730-b610-922e53d2c6c2.png)

![image-161](https://user-images.githubusercontent.com/53825204/220627423-2fa29c83-8d76-47c7-87ec-81341b63e08e.png)


6.4 Generate Output object: Analysis > Output

![image-162](https://user-images.githubusercontent.com/53825204/220627432-3106090d-7c3a-4a6a-a7bd-f6e65646381f.png)

![image-163](https://user-images.githubusercontent.com/53825204/220627447-9014e6a6-9c1b-4bef-b831-58319a908769.png)


6.5 Generate Histogram Sampling Analysis object: Analysis > Hist Sampling Analysis

![image-164](https://user-images.githubusercontent.com/53825204/220627459-f27e87fa-fe3e-4e28-b355-1eca88cba0ac.png)

![image-165](https://user-images.githubusercontent.com/53825204/220627467-ef205fe4-b412-451d-ab1e-824e75521503.png)



6.6 Run this Histogram Sampling Analysis object.

6.7 Show Plot result:

![image-166](https://user-images.githubusercontent.com/53825204/220627484-f8b5a441-6db1-45b2-98ad-e547ec59aa25.png)


6.8 Show text result:

![image-167-1024x308](https://user-images.githubusercontent.com/53825204/220627506-c63f31f5-001d-49c7-a849-43963620fed6.png)


6.9 To determine the probability of failure, using the CDF diagram in the plot, the CDF value is read at 18, which is equal to 0.996972. Given that the negative sign was omitted from the limit state function, the value of the probability of failure is now obtained: using Eq. (3).

![image-168](https://user-images.githubusercontent.com/53825204/220627533-d3668230-427d-4ced-847f-2dda16968053.png)


The reliability index for this failure probability is determined from Eq. (4).

![image-169](https://user-images.githubusercontent.com/53825204/220627550-bfffc192-dbc4-45e1-8abc-3d2e22492f7c.png)


# **7. Prepare for Optimization Analysis**


7.1 Generate Output object: Analysis > Output

![image-170](https://user-images.githubusercontent.com/53825204/220627569-8eb43ad5-0fb0-4b48-a501-4a3c17e534e8.png)

![image-171](https://user-images.githubusercontent.com/53825204/220627583-b73f12cb-7c3c-4790-8b9d-f4955cf15700.png)



7.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method

![image-172](https://user-images.githubusercontent.com/53825204/220627615-f03bc12e-f09d-43f4-a6fb-a9b0525a3cf0.png)

![image-173](https://user-images.githubusercontent.com/53825204/220627626-cbc63db5-2476-49b3-a611-d59e0f1b96a2.png)


SLSQP Method

![image-174](https://user-images.githubusercontent.com/53825204/220627645-45a5a4d0-f61a-406c-abf4-de086675052b.png)

![image-175](https://user-images.githubusercontent.com/53825204/220627655-742fd758-bae4-4481-96b6-2db12932747b.png)


COBYLA Method

![image-176](https://user-images.githubusercontent.com/53825204/220627668-f44dfc63-c991-4a1d-9d42-9c370b45b525.png)

![image-177](https://user-images.githubusercontent.com/53825204/220627688-2206c58c-4d10-42a2-af5f-b91fb59f2c6a.png)



7.3 Run this Optimization object.

7.4 Show the Plot and Text result of each method:

TRSQP Method

![image-178](https://user-images.githubusercontent.com/53825204/220627729-8fb4c7c6-c4fe-4597-b3fa-0af5fb6d58e0.png)


SLSQP Method

![image-180](https://user-images.githubusercontent.com/53825204/220627749-3f9f8da0-63c5-4103-a559-dc462ef24c00.png)



COBYLA Method

![image-182](https://user-images.githubusercontent.com/53825204/220627764-d30c52c5-885a-4000-b4ec-fbb7966db043.png)

# **8. References**


[1] Ditlevsen O, Madsen HO. Structural Reliability Methods. vol. 178. Wiley New York; 2005.

[2] Hong HP, Lind NC. Approximate reliability analysis using normal polynomial and simulation results. Struct Saf 1996;18:329–39. https://doi.org/10.1016/S0167-4730(96)00018-5.

[3] Lu ZH, Cai CH, Zhao YG, Leng Y, Dong Y. Normalization of correlated random variables in structural reliability analysis using fourth-moment transformation. Struct Saf 2020;82:101888. https://doi.org/10.1016/j.strusafe.2019.101888.

[4] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.