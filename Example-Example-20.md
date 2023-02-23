# **Example 20**

[0. Example 20](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-20/#(0.))

[1. Steps to prepare this example in BI (before analysis)](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-20#1-steps-to-prepare-this-example-in-bi-before-analysis)

[2. Prepare for FORM Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-20#2-Prepare-for-FORM-Analysis)

[3. Prepare for Optimization Analysis](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-20#3-prepare-for-optimization-analysis)

[4. References](https://github.com/Mehrshad-Ghorbanzadeh/BI/wiki/Example-Example-20#4-references)

# **0. Example 20**

This example has a linear limit state function in physical space as Eq. (1) [1,2].


![image-821](https://user-images.githubusercontent.com/53825204/220891260-40d2cb51-2888-4999-a5aa-c7d827ce65c8.png)



A ten-story building with a mass damper attached on the top floor under seismic excitation (El Centro, 1940) has been investigated. The properties of this building are shown in Table 1.


Table 2 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-822](https://user-images.githubusercontent.com/53825204/220891313-a3c117d2-fdd1-4506-b5bd-a728cd8988be.png)


Table 2 shows the correlation matrix, the number, and the statistical moment of random variables for this example.


![image-823](https://user-images.githubusercontent.com/53825204/220891330-ff7d4465-ac01-4471-8e7a-00a160348ed5.png)

The probability density function for random variables is in accordance with Eq. (2).


![image-824](https://user-images.githubusercontent.com/53825204/220891421-bcc15352-929a-4bca-a62a-908716e3dde2.png)



# **1. Steps to prepare this example in BI (before analysis):**

1.1 Generate Random Variable object: Define > Variable > RandomVariable


![image-826](https://user-images.githubusercontent.com/53825204/220891499-cbfaacc2-9e66-4c4f-9ceb-861130434e30.png)



![image-827](https://user-images.githubusercontent.com/53825204/220891543-53d7981e-755f-436e-9ced-6ff7d16767d0.png)


![image-828](https://user-images.githubusercontent.com/53825204/220891555-375d46b8-97ee-4ddf-9bc2-647cb48a9e85.png)






1.2 Generate Model object: Define > Model

![image-829](https://user-images.githubusercontent.com/53825204/220891608-e58f22b7-4e42-49fd-a62c-a26519f48bc3.png)



![image-830](https://user-images.githubusercontent.com/53825204/220891636-4973b5f0-4404-407a-88d9-8c24c7862db0.png)



1.3 Generate Response object: Define > Response


![image-831](https://user-images.githubusercontent.com/53825204/220891663-d6903f68-5286-46db-ab2f-dc0d8aeeabd6.png)



![image-832](https://user-images.githubusercontent.com/53825204/220891676-9ac0c4dc-e751-456e-b56a-14d78571336a.png)




1.4 Generate Limit State Function object: Define > Limit State Function

![image-833](https://user-images.githubusercontent.com/53825204/220891713-f16b3a6a-38c0-4834-abe3-611f06f687ea.png)


![image-834](https://user-images.githubusercontent.com/53825204/220891762-cff7a355-4d72-485d-a699-8f4b60fb8a71.png)




# **2. Prepare for FORM Analysis**


2.1 Generate Nataf Transformation object: Analysis > Transformer



![image-835](https://user-images.githubusercontent.com/53825204/220891796-36b54fa3-06c5-46ec-8234-e7af72d6a02d.png)


![image-836](https://user-images.githubusercontent.com/53825204/220891810-822ff124-4a29-4e31-9f11-cf9c9d8b5fbc.png)




2.2 Generate Convergence Checker object: Analysis > Convergence Checker


![image-837](https://user-images.githubusercontent.com/53825204/220891847-369f29f9-d519-4db9-aa9b-641520bd9e0a.png)



![image-838](https://user-images.githubusercontent.com/53825204/220891866-d548b55a-e3ce-4cdc-b726-a667063a3532.png)


2.3 Generate Step Direction Searcher object: Analysis > Step Direction Searcher


![image-839](https://user-images.githubusercontent.com/53825204/220891929-97984d2d-a3b9-44e7-a3b9-a775cf9c3a1a.png)



![image-840](https://user-images.githubusercontent.com/53825204/220891944-4cb283bb-be0f-4d5a-9917-86d195b2d44d.png)



2.4 Generate Merit Checker object: Analysis > Merit Checker


![image-841](https://user-images.githubusercontent.com/53825204/220891988-585ed9ec-7316-44af-9a95-82fb98ab763e.png)



![image-842](https://user-images.githubusercontent.com/53825204/220892003-529c3c57-9c69-47d4-a51c-177aa3df36ba.png)



2.5 Generate Step Size Searcher object: Analysis > Step Size Searcher

In this part, you need to insert the name of the previous object, which is created in step 2.4.


![image-843](https://user-images.githubusercontent.com/53825204/220892042-fa31af45-6265-45a9-b4d1-68952745bac6.png)




![image-844](https://user-images.githubusercontent.com/53825204/220892061-1ddf1206-de69-4b31-b732-0ab152c759d9.png)



2.6 Generate Solver object: Analysis > Solver

In this part, you need to insert the names of previous objects, which are created in steps 2.1, 2.2, 2.3, and 2.5.

![image-845](https://user-images.githubusercontent.com/53825204/220892101-48016853-b02c-441d-8a9f-99ca0a3c157e.png)



![image-846](https://user-images.githubusercontent.com/53825204/220892122-69fced75-bfa4-4acf-b540-9f945f5d2940.png)




2.7 Generate Output object: Analysis > Output


![image-847](https://user-images.githubusercontent.com/53825204/220892169-08dde4e7-b032-4e9a-98cd-c3e120e77e54.png)


![image-848](https://user-images.githubusercontent.com/53825204/220892182-cd4a061f-4e09-401c-89e9-68dc4b23abbe.png)




2.8 Generate FORM Analysis object: Analysis > FORM Analysis 


![image-849](https://user-images.githubusercontent.com/53825204/220892220-d69c866d-1ee3-4ca6-8979-72629c7057cb.png)



![image-850](https://user-images.githubusercontent.com/53825204/220892239-79470ada-b2e2-4020-9ac2-5a0685d1e25a.png)




2.9 Run this FORM Analysis object.


2.10 Show Plot result:


![image-851](https://user-images.githubusercontent.com/53825204/220892325-e3e71432-11c8-46bf-9e2b-c7a48e088a9b.png)


![image-852](https://user-images.githubusercontent.com/53825204/220892354-9c2946c0-d043-4fa9-ad4e-b2d406cd46d9.png)




2.11 Show text result:



![image-853](https://user-images.githubusercontent.com/53825204/220892430-aa5cd602-762d-466b-99cf-dbaddfbaca69.png)



![image-854](https://user-images.githubusercontent.com/53825204/220892451-454a77e0-a7ba-4624-a7d5-a86bea68c282.png)




# **3. Prepare for Optimization Analysis**

3.1 Generate Output object: Analysis > Output


![image-855](https://user-images.githubusercontent.com/53825204/220892500-728f225b-2f23-478f-b13b-7cbc1595b49d.png)


![image-856](https://user-images.githubusercontent.com/53825204/220892510-ab29bc8f-ffaf-4189-a354-02191bf6ce9b.png)


3.2 Generate Optimization Analysis object: Analysis > Optimization


TRSQP Method


![image-857](https://user-images.githubusercontent.com/53825204/220892557-ddd67fb1-feb8-4107-ad47-35ffad8ca629.png)



![image-858](https://user-images.githubusercontent.com/53825204/220892572-68fbceea-c244-449d-9c7d-c9926ca4dbe1.png)




SLSQP Method


![image-859](https://user-images.githubusercontent.com/53825204/220892609-177ce3c7-b2c8-4cee-8c6d-5eb108cef71e.png)



![image-860](https://user-images.githubusercontent.com/53825204/220892630-edb4671c-dfd6-4a53-82af-514032552ec4.png)




COBYLA Method



![image-861](https://user-images.githubusercontent.com/53825204/220892658-d50d5e78-2392-49eb-ab88-73ebe58780ea.png)



![image-862](https://user-images.githubusercontent.com/53825204/220892686-d63f8175-2f75-458a-a506-3ec84c0780f7.png)





3.3 Run this Optimization object.

3.4 Show the Plot and Text result of each method:


TRSQP Method


![image-863](https://user-images.githubusercontent.com/53825204/220892726-8405b83a-9f68-4ada-a8f6-04898f123e15.png)


![image-864](https://user-images.githubusercontent.com/53825204/220892733-338354ec-43b6-4cfd-ad52-54dbbf94423f.png)



SLSQP Method



![image-865](https://user-images.githubusercontent.com/53825204/220892765-c2eda7e4-fc40-4e07-990d-c4cff80ea949.png)



![image-866](https://user-images.githubusercontent.com/53825204/220892777-80bdcc9b-e3c5-4b08-a95b-dfe8aea7e7b1.png)



COBYLA Method


![image-867](https://user-images.githubusercontent.com/53825204/220892832-2975cfb2-de4c-40d3-936a-4ff05652c557.png)


![image-868](https://user-images.githubusercontent.com/53825204/220892864-43bbdae8-27b4-458e-8034-6ea5d1d2034f.png)



# **4. References**

[1] Hadi MNS, Arfiadi Y. Optimum Design of Absorber for MDOF Structures. J Struct Eng 1998;124:1272–80. https://doi.org/10.1061/(asce)0733-9445(1998)124:11(1272).

[2] Kaveh A, Mohammadi S, Khadem Hosseini O, Keyhani A, Kalatjari VR. Optimum parameters of tuned mass dampers for seismic applications using charged system search. Iran J Sci Technol – Trans Civ Eng 2015;39:21–40.