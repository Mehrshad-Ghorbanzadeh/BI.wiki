# **Model-OpenSees**

![image-25](https://user-images.githubusercontent.com/53825204/220589783-79aac86a-4769-4ddf-8996-f971b37b3846.png)

![image-26](https://user-images.githubusercontent.com/53825204/220589793-48b9d06a-edda-4f7d-a3cc-3cb91025190c.png)



# **Address in BI**

Define Menu > Model Action > OpenSees item in Combobox


# **Properties**

Object Name:

* Name of the object in BI

* Authorized names are made using the letters of the alphabet and numbers, except the first letter. Use of “_” and space is not allowed.

* It is not allowed to use the names in the Pane Model

File Name:

* Name of Python file which is included in the OpenSeespy model

* In the header of this file: (import openseespy.opensees as ops), and use the function same as (ops.node, ops.element, etc)

* At the end of this file: define your model output the same as (ops.result = modeloutput), for example: ops.result = ops.nodeDisp(3,1)

Variables:
* Name of Random Variables which are used to generate an OpenSees Model