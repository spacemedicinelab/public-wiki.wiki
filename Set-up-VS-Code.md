
## Download the latest VS Code
https://code.visualstudio.com/

## Install Python/Jupyter extensions
In the Extensions page (left bar, icon looks like 4 squares), search `python`

![Search Python in Extensions](https://github.com/spacemedicinelab/hbot-analysis-python/assets/14019905/feb92757-cdf2-4f97-b6d3-b5c307852f92)

Install the first one, which should be the latest official `Python` extension published by Microsoft, also install its extension pack `Pylance`.


Search `Jupyter` in Extensions, install the first one which should also be the official extension published by Microsoft. This already includes a pack of 4 other extension. 
![Search Jupyter in Extensions](https://github.com/spacemedicinelab/hbot-analysis-python/assets/14019905/ba2bfa12-479a-4e9f-a324-93b3a75c60cb)

## Open notebook in VS Code
### Change Python kernel
![vscode_change_kernel](https://github.com/spacemedicinelab/hbot-analysis-python/assets/14019905/0018a7c3-bbfa-4221-8e5b-06eddd5a5cf1)

If you cannot find the conda environment we just created in the previous step [Set up Conda Environment](Set-up-Conda-Environment). You need to go through the menu to find it:

Select Another Kernel... > Python Environments... > hbot-dev (Python 3.8.16)

The kernel should show the name of the conda environment:  <img width="639" alt="kernel selected hbot-dev" src="https://github.com/spacemedicinelab/hbot-analysis-python/assets/14019905/98cc60b9-614c-4e09-a5a6-d93278f10f83">


### Run Python code blocks
Now you should be able to run the code by clicking the ▶️ button.

The two ▶️ buttons on the top right corner are also useful to know: "run all the code above this point" and "run all the code after this point."

![vscode_run_nodebook](https://github.com/spacemedicinelab/hbot-analysis-python/assets/14019905/e9cfa7c0-57d4-4213-b62e-fa7c573174c2)


If the code ran without errors, you should see a green checkmark at the bottom (and how long did it take to run that block of code):