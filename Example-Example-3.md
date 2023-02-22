# **Example 3**

[0. Example 3](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3#2-prepare-for-form-analysis)

[3. Prepare for SORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3#3-prepare-for-sorm-analysis)

[4. Prepare for FOTM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3#4-prepare-for-fotm-analysis)

[5. Prepare for Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3#5-prepare-for-sampling-analysis)

[6. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3#6-prepare-for-optimization-analysis)

[7. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-3#7-references)

# **0. Example 3**

This example has a linear limit state function in physical space as Eq. (1) [1,2].

![image-241](https://user-images.githubusercontent.com/53825204/220645979-fcd7dd4d-b616-4553-a8b5-2eecf87bcaad.png)


Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-242](https://user-images.githubusercontent.com/53825204/220646122-af413bfa-f80b-4409-bafb-cf3505f3f391.png)


The probability density function for random variables is in accordance with Eq. (2) and Eq. (3).


![image-243](https://user-images.githubusercontent.com/53825204/220646351-6970b8d3-b968-4e7b-95fe-7b953bd61d78.png)

# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-244](https://user-images.githubusercontent.com/53825204/220646411-98bec07e-0106-45ab-ab14-b880ff61827c.png)

![image-245](https://user-images.githubusercontent.com/53825204/220646434-810169ec-eece-4e57-8449-892b5d711d02.png)

![image-246](https://user-images.githubusercontent.com/53825204/220646456-e1247bd9-d5aa-4aa1-9119-127223f65da4.png)


![image-247](https://user-images.githubusercontent.com/53825204/220646480-55770353-b451-4740-9a27-e0b59508af7f.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-248](https://user-images.githubusercontent.com/53825204/220646541-7a87f772-1601-4230-b2d8-424b18f37fde.png)


![image-249](https://user-images.githubusercontent.com/53825204/220646579-bee7b27c-786b-4dc8-84f2-3d4db7f7ea8e.png)

![image-250](https://user-images.githubusercontent.com/53825204/220646803-8da3a9e9-d27e-49e7-ba68-77eb5727358c.png)

![image-251](https://user-images.githubusercontent.com/53825204/220646819-767f39f8-398d-4100-b5ab-b8d24b45d49e.png)


1.3 Generate Limit State Function object: Define > Limit State Function

![image-252](https://user-images.githubusercontent.com/53825204/220646882-bc7f95c1-e0d6-4668-b5f2-d5a54ee591b5.png)

![image-253](https://user-images.githubusercontent.com/53825204/220646893-88d6a897-156c-47a9-b71f-78ecdf91798b.png)



# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-254](https://user-images.githubusercontent.com/53825204/220646943-a3956847-d1d2-4b17-b568-3a0cd83fd0f7.png)


![image-255](https://user-images.githubusercontent.com/53825204/220646968-4083fc07-1900-4967-b2fa-cf9ed3cc3cc8.png)


2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-256](https://user-images.githubusercontent.com/53825204/220647007-c9b8c232-3fc7-4ef6-93bb-78c2c1027f0f.png)


![image-257](https://user-images.githubusercontent.com/53825204/220647037-8fcc28a9-195d-4907-9a90-d1fbd84ce67b.png)


2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher

![image-258](https://user-images.githubusercontent.com/53825204/220647099-bb2ba9b0-5dce-406b-878a-1fd940af89d5.png)


![image-259](https://user-images.githubusercontent.com/53825204/220647117-d4ec8288-f187-462b-9d29-97e997ce87af.png)


2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-260](https://user-images.githubusercontent.com/53825204/220647161-e69405c5-49ea-4fa2-a7d0-9f537ff38f60.png)


![image-261](https://user-images.githubusercontent.com/53825204/220647178-014dfaa6-587f-41e4-bd31-3f47eb23c4fd.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.


![image-262](https://user-images.githubusercontent.com/53825204/220647256-1972e421-b8ea-4112-80fb-165c7a16b3cc.png)

![image-263](https://user-images.githubusercontent.com/53825204/220647276-5fe4f30f-acab-4772-aa2a-7313aea792c5.png)


2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-264](https://user-images.githubusercontent.com/53825204/220647392-bba144c7-0647-461d-8dbc-d1b6ec185670.png)


![image-265](https://user-images.githubusercontent.com/53825204/220647413-fa2ce364-814e-4459-8f53-32e185987148.png)



2.7 Generate Output object: Analysis > Output

![image-266](https://user-images.githubusercontent.com/53825204/220647458-ccc1b416-65b9-426c-b2fa-d53fa5302ebd.png)


![image-267](https://user-images.githubusercontent.com/53825204/220647504-9b3c2843-4a0f-41dd-aecb-a8334946412f.png)


2.8 Generate FORM Analysis object: Analysis > FORM Analysis

![image-268](https://user-images.githubusercontent.com/53825204/220647550-0598d77b-d5e3-487a-a00e-13e385cbe1b9.png)

![image-269](https://user-images.githubusercontent.com/53825204/220647574-106fbaf1-f135-471c-9810-b5be4331d079.png)



2.9 Run this FORM Analysis object.

2.10 Show Plot result:

![image-270](https://user-images.githubusercontent.com/53825204/220647623-fe61e1ca-a632-4527-8761-9d34ef63fc7e.png)



2.11 Show text result:

![image-271](https://user-images.githubusercontent.com/53825204/220647681-9fec97ce-ec1c-410b-bd95-ce23349921a7.png)



# **3. Prepare for SORM Analysis**

3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output


![image-272](https://user-images.githubusercontent.com/53825204/220647794-87d1babc-d09c-44a7-9141-6818506fc2b3.png)

![image-273](https://user-images.githubusercontent.com/53825204/220647843-236c3102-bfa6-4218-a00f-d7e241dc29ca.png)



3.3 Generate SORM Analysis object: Analysis > SORM Analysis

![image-274](https://user-images.githubusercontent.com/53825204/220667472-345fc041-058c-4b28-bfdd-0d0f5e1860c6.png)

![image-275](https://user-images.githubusercontent.com/53825204/220667520-565ab6c9-ca31-402f-9a0e-20217e4faa4d.png)


3.4 Run this SORM Analysis object.

3.5 Plot result is the same as FORM Analysis

3.6 Show text result: (After FORM Analysis results, there is the SORM Analysis result.)

![image-276](https://user-images.githubusercontent.com/53825204/220667569-fd2d0220-45e8-480f-98c7-36ef6ccc3d78.png)



# **4. Prepare for FOTM Analysis**


4.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

4.2 Generate Output object: Analysis > Output


![image-277](https://user-images.githubusercontent.com/53825204/220668263-b7c2ac7d-0f06-4f9f-ab92-f0d524f62487.png)


![image-278](https://user-images.githubusercontent.com/53825204/220668611-83097b9b-783f-46b3-84a5-6fc877df1a30.png)




4.3 Generate FOTM Analysis object: Analysis > FOTM Analysis

![image-279](https://user-images.githubusercontent.com/53825204/220668666-0fde219b-21a8-431f-832a-b1e18b595594.png)

![image-280](https://user-images.githubusercontent.com/53825204/220668740-b0de43f9-1e66-4e0e-843e-64a25686502c.png)


4.4 Run this FOTM Analysis object.

4.5 Show Plot result:

![image-281](https://user-images.githubusercontent.com/53825204/220668797-97779d6e-1b0d-4c36-baa6-e1be98062572.png)



4.6 Show text result:

![image-282](https://user-images.githubusercontent.com/53825204/220668858-c86098b5-604a-42f4-aa38-f4ab466754e2.png)



# **5. Prepare for Sampling Analysis**


5.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

5.2 Generate Random Number Generator object: Analysis > Random Number Gen

![image-283](https://user-images.githubusercontent.com/53825204/220668953-0c661dc3-259d-4920-8fb4-23afc950e51d.png)

![image-284](https://user-images.githubusercontent.com/53825204/220668992-8318c9ae-2e1d-4308-b1a5-56f0d812e911.png)


5.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator

![image-285](https://user-images.githubusercontent.com/53825204/220669061-349f8c0b-e76b-41d6-8a87-1cc93061ca1f.png)

![image-286](https://user-images.githubusercontent.com/53825204/220669123-daafe163-0637-4a35-bbdc-ddf6a12d41f6.png)


5.4 Generate Output object: Analysis > Output

![image-287](https://user-images.githubusercontent.com/53825204/220669556-df04c95a-c415-4864-be3c-4f5e12c84bae.png)

![image-288](https://user-images.githubusercontent.com/53825204/220669637-de5df129-58a5-40f3-9968-20ee1f713f27.png)



5.5 Generate Sampling Analysis object: Analysis > Sampling Analysis

![image-289](https://user-images.githubusercontent.com/53825204/220669702-9e1ece83-cc01-4b3c-865d-b7d9a245dc75.png)

![image-290](https://user-images.githubusercontent.com/53825204/220669782-9eb3b017-b55a-43e2-b540-28b3643230d5.png)



5.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

5.7 Show Plot result:

![image-291](https://user-images.githubusercontent.com/53825204/220669848-13070c47-c9a5-4c1a-9083-4a6c439c2d9e.png)



5.8 Show text result:

![image-292](https://user-images.githubusercontent.com/53825204/220669908-baccc718-6fcc-43a3-8913-b8632c1bdb56.png)


# **6. Prepare for Optimization Analysis**


6.1 Generate Output object: Analysis > Output

![image-293](https://user-images.githubusercontent.com/53825204/220670178-f11c2f5f-c1f6-49fc-85d2-7c410ee7ef43.png)

![image-294](https://user-images.githubusercontent.com/53825204/220670218-154877a2-3a3e-4c60-aaa0-d2c2813baddf.png)



6.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method

![image-295](https://user-images.githubusercontent.com/53825204/220670352-0a2df051-3a1f-4444-977c-c3d75663abfd.png)

![image-296](https://user-images.githubusercontent.com/53825204/220670404-7fdd233a-32ff-4162-9c1b-92482e01faed.png)


SLSQP Method

![image-297](https://user-images.githubusercontent.com/53825204/220670446-51900742-dcd9-410d-b01c-980784972524.png)

![image-298](https://user-images.githubusercontent.com/53825204/220670496-62f837e6-4530-4c1f-b14d-8f7522f67e6d.png)


COBYLA Method

![image-299](https://user-images.githubusercontent.com/53825204/220670571-106bb983-a3f9-409b-8ab0-34734469cff2.png)

![image-300](https://user-images.githubusercontent.com/53825204/220670601-e24a2799-8200-42c1-8492-5c6dca120a90.png)



6.3 Run this Optimization object.

6.4 Show the Plot and Text result of each method:

TRSQP Method

![image-301](https://user-images.githubusercontent.com/53825204/220670674-29d4e842-905b-4684-9437-7170a6756e65.png)



SLSQP Method

![image-302](https://user-images.githubusercontent.com/53825204/220670731-4f6eecb7-b3f9-434c-a058-8eadf7c8a124.png)




COBYLA Method

![image-303](https://user-images.githubusercontent.com/53825204/220670799-1e8216e1-2dd1-4a69-878c-6f1bef88eb48.png)



# **7. References**

[1] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.

[2] Der Kiureghian A, Liu P. Structural Reliability under Incomplete Probability Information. J Eng Mech 1986;112:85–104. https://doi.org/10.1061/(asce)0733-9399(1986)112:1(85).