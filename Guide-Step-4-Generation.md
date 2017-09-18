# Telosys User Guide - Step #4 - Code generation

Once you have a valid model and a least a bundle of templates, you are ready to generate your code.

**`gen`** is the only command you need to generate your code.

The syntax is : **`gen entities templates [-r]`**

* **`entities`** : a **list of entities** separated by a comma (,) or **"*"** for all 

* **`templates`** : a **list of templates** separated by a comma (,) or **"*"** for all 

* **` -r `** to copy the static resources provided by the bundle (if any)


You can use it in different ways : 

**`gen  *  * `** or **`gen  *  * -r`** is the simplest way 
  it generates the code for "all the entities of the model" using "all the templates of the current bundle"

**`gen  Driver  * `** generates the code for 

  * only the entities having "Driver" in their name

  * all the templates of the current bundle

**`gen Car,Dri  * `** 

  * only the entities having "Car" or "Dri" in their name

  * all the templates of the current bundle

**`gen * dao`** 

  * all the entities of the current model

  * only the templates having "dao" in their name

**`gen Car,Dri  dao,controller`** 

  * only the entities having "Car" or "Dri" in their name

  * only the templates having "dao" or "controller" in their name

> NB : 
> You must have defined the **current model** and the **current bundle** before using the **gen** command.
