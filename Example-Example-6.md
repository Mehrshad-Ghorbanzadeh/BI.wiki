# **Example 6**

[0. Example 6](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#2-prepare-for-form-analysis)

[3. Prepare for FOTM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#3-prepare-for-fotm-analysis)

[4. Prepare for Sampling Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#4-prepare-for-sampling-analysis)

[5. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#5-prepare-for-optimization-analysis)

[6. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-6#6-references)

# **0. Example 6**

This example has a linear limit state function in physical space as Eq. (1) [1].


![image-450](https://user-images.githubusercontent.com/53825204/220704547-5cad1442-504b-433a-a086-cb5ae52e490a.png)




Table 1 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-451](https://user-images.githubusercontent.com/53825204/220704627-2463e0ce-f898-445b-94d9-bc7e2e8fe7c7.png)



The probability density function for random variables is in accordance with Eq. (2) and Eq. (3).


![image-452](https://user-images.githubusercontent.com/53825204/220704679-15af36fd-7709-4c7f-afa5-8886baffa5be.png)


# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable

![image-453](https://user-images.githubusercontent.com/53825204/220704736-19c9c554-7355-48dc-9ac6-bd6f2ff0ce3b.png)

![image-454](https://user-images.githubusercontent.com/53825204/220704780-a0bf5650-0099-4430-b500-b154d728933d.png)

![image-455](https://user-images.githubusercontent.com/53825204/220704809-ed8fae0b-8637-47f7-b32f-82d5469d4dda.png)


1.2 Generate Correlation Coefficient object: Define > Correlation

![image-456](https://user-images.githubusercontent.com/53825204/220704879-3995f521-6c86-4425-ad5e-74f079767425.png)


![image-457](https://user-images.githubusercontent.com/53825204/220704887-3d0a89f8-a1e1-49e6-b7ea-156a227de811.png)

1.3 Generate Limit State Function object: Define > Limit State Function


![image-458](https://user-images.githubusercontent.com/53825204/220705790-63e969f8-aad0-4bde-b3ce-b5527e806f6b.png)


![image-459](https://user-images.githubusercontent.com/53825204/220705010-e8d5308e-0f52-4248-86ab-3e99dd2fa48a.png)


# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer

![image-460](https://user-images.githubusercontent.com/53825204/220706627-29f1d190-ba1d-4393-9c44-6ca02669d565.png)


![image-461](https://user-images.githubusercontent.com/53825204/220705269-775f3ef2-401a-425b-9335-db8d36631a80.png)



2.2 Generate Convergence Checker object: Analysis > Convergence Checker

![image-462](https://user-images.githubusercontent.com/53825204/220706665-5e1eb0e2-eee7-45a5-83c9-c8ed15bd9e0b.png)

![image-463](https://user-images.githubusercontent.com/53825204/220706678-cce131da-2a5a-43d3-95a8-e5692b594bf5.png)



2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-464](https://user-images.githubusercontent.com/53825204/220706717-17e92910-6c1f-4a80-b332-2358541323d4.png)

![image-465](https://user-images.githubusercontent.com/53825204/220706723-fc100678-0047-4368-a2be-942e6143a496.png)


2.4 Generate Merit Checker object: Analysis > Merit Checker

![image-466](https://user-images.githubusercontent.com/53825204/220706784-f42a9eab-83cf-4da2-b6cc-4b3c88bf19c0.png)


![image-467](https://user-images.githubusercontent.com/53825204/220706794-9c6b6b56-e316-458c-9487-10ecc987cf46.png)


2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.

![image-468](https://user-images.githubusercontent.com/53825204/220706842-4378e5fa-1c47-4eb9-99af-aa3264cc70c9.png)

![image-469](https://user-images.githubusercontent.com/53825204/220706861-16ee554d-eab8-4309-bcd8-cb70cfa7a0ba.png)




2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-470](https://user-images.githubusercontent.com/53825204/220706997-0680e469-ca02-4b13-8ee0-120dacd5eef8.png)


![image-471](https://user-images.githubusercontent.com/53825204/220707042-8daaebbb-9591-456f-9891-fc1162714fdd.png)


2.7 Generate Output object: Analysis > Output

![image-472](https://user-images.githubusercontent.com/53825204/220707089-4857416b-89bc-4ef1-adb7-627cc96c45bf.png)

![image-473](https://user-images.githubusercontent.com/53825204/220707123-ff79787a-73db-431a-b72c-5993b30d96b8.png)


2.8 Generate FORM Analysis object: Analysis > FORM Analysis

![image-474](https://user-images.githubusercontent.com/53825204/220707162-64b02eae-a862-4eb0-af67-30b405bccfe7.png)

![image-475](https://user-images.githubusercontent.com/53825204/220707386-1ff8c8a0-a49c-4ef8-9aa1-4c295ea25c13.png)


2.9 Run this FORM Analysis object.

2.10 Show Plot result:


![image-476](https://user-images.githubusercontent.com/53825204/220707247-36405923-9627-487c-b824-c3b00f62e2fb.png)



2.11 Show text result:


![image-477](https://user-images.githubusercontent.com/53825204/220707433-a14d839e-bae0-454a-9b14-a6cd8d5cd4e3.png)


# **3. Prepare for FOTM Analysis**


3.1 Use Solver object in FORM Analysis. Step 2.5 shows this object.

3.2 Generate Output object: Analysis > Output


![image-478](https://user-images.githubusercontent.com/53825204/220707528-8eee2986-aa38-4619-8cab-8f146455ab89.png)


![image-479](https://user-images.githubusercontent.com/53825204/220707534-7d78dd91-fcab-4935-83a1-94ec3ac297c5.png)



3.3 Generate FOTM Analysis object: Analysis > FOTM Analysis


![image-480](https://user-images.githubusercontent.com/53825204/220707579-e31bca79-0290-422c-acef-c8322cbd30e1.png)

![image-481](https://user-images.githubusercontent.com/53825204/220707589-25eed449-3e6c-422c-bd47-00fdc91868f5.png)



3.4 Run this FOTM Analysis object.

3.5 Show Plot result:

![image-482](https://user-images.githubusercontent.com/53825204/220707627-481051d9-2fb9-4d13-ba72-8e20b4b67b18.png)



3.6 Show text result:


![image-483](https://user-images.githubusercontent.com/53825204/220707682-57f960d8-cb2a-4743-9e00-31ecbc786273.png)


# **4. Prepare for Sampling Analysis**


4.1 Use Nataf Transformer object in FORM Analysis. Step 2.1 shows this object.

4.2 Generate Random Number Generator object: Analysis > Random Number Gen

![image-484](https://user-images.githubusercontent.com/53825204/220707742-ddf3a89b-5cd4-410a-8647-c1ce46b16a08.png)


![image-485](https://user-images.githubusercontent.com/53825204/220707771-89f262e0-d2ed-4566-a0cf-a9c13541a754.png)


4.3 Generate Accumulator (Failure Probability) object: Analysis > Accumulator

![image-486](https://user-images.githubusercontent.com/53825204/220707831-7e5c4413-92e5-49bd-b3c3-3af7d55f54ca.png)

![image-487](https://user-images.githubusercontent.com/53825204/220707849-b3c3c223-4cd2-4223-b791-3708e5fc7841.png)


4.4 Generate Output object: Analysis > Output

![image-488](https://user-images.githubusercontent.com/53825204/220707919-fee163cf-63c1-4e32-9c48-2975365d44c3.png)

![image-489](https://user-images.githubusercontent.com/53825204/220707925-08dbbca9-f808-41a1-95e5-11d02357dc12.png)


4.5 Generate Sampling Analysis object: Analysis > Sampling Analysis

![image-490](https://user-images.githubusercontent.com/53825204/220707981-8b87742c-ae70-43ad-93a6-7761487df074.png)


![image-491](https://user-images.githubusercontent.com/53825204/220707993-d26e86d0-0f8b-4325-be8f-0605b239eb51.png)


4.6 First Run Form Analysis, then run this Sampling Analysis object. (For fast convergence)

4.7 Show Plot result:



![image-492](https://user-images.githubusercontent.com/53825204/220708041-e19ef51e-d474-48ab-9cbf-86b89ad92b29.png)




4.8 Show text result:


![image-493](https://user-images.githubusercontent.com/53825204/220708089-d1f542f2-03f4-42bb-aa5f-4469e2c337a0.png)



# **5. Prepare for Optimization Analysis**


5.1 Generate Output object: Analysis > Output

![image-494](https://user-images.githubusercontent.com/53825204/220708149-896d2825-3d56-418e-a281-2f92f7be6c07.png)


![image-495](https://user-images.githubusercontent.com/53825204/220708156-42542993-c8c3-4f60-a980-5d261832ea71.png)


5.2 Generate Optimization Analysis object: Analysis > Optimization

TRSQP Method


![image-496](https://user-images.githubusercontent.com/53825204/220708216-7d30f5ae-7cfe-4a20-aac3-bc69edb7a7a2.png)


![image-497](https://user-images.githubusercontent.com/53825204/220708224-bf083e33-3ae3-4dff-ab7f-a630a3cdb17e.png)

SLSQP Method

![image-498](https://user-images.githubusercontent.com/53825204/220708195-8c6afec3-eeb6-42cb-bb8b-a462f2bcd8a6.png)

![image-499](https://user-images.githubusercontent.com/53825204/220708202-bb8f5773-aa0e-485d-ac72-6efa5b64d839.png)

COBYLA Method

![image-500](https://user-images.githubusercontent.com/53825204/220708300-890e5c26-eeec-40f2-a8dd-4f2387e108e3.png)


![image-501](https://user-images.githubusercontent.com/53825204/220708304-b4bdd88b-5ecf-4f16-a976-76b167389362.png)


5.3 Run this Optimization object.

5.4 Show the Plot and Text result of each method:

TRSQP Method


![image-502](https://user-images.githubusercontent.com/53825204/220708338-ef7d449a-1064-4d89-a186-bc12c8f2f593.png)





SLSQP Method


![image-502](https://user-images.githubusercontent.com/53825204/220708377-d1f33027-7895-49fe-ab35-26b6c61d4d81.png)






COBYLA Method



![image-503](https://user-images.githubusercontent.com/53825204/220708427-15aa41a1-4576-4b40-a3b7-0b19d428d5d4.png)




# **6. References**

[1] Lu Z-H, Cai C-H, Zhao Y-G. Structural Reliability Analysis Including Correlated Random Variables Based on Third-Moment Transformation. J Struct Eng 2017;143:04017067. https://doi.org/10.1061/(asce)st.1943-541x.0001801.