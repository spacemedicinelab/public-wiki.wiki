After setting up the VS Code packages once, for each new notebook script you just need to do step 5 to get it up and running with `py-11`
***

### 1. Download the latest VS Code
https://code.visualstudio.com/

If you are on a Mac, you may need to manually move the executable `Visual Studio Code.app` from the Downloads to your Applications folder. 
Just drag the file over like so:

<img width="476" alt="Drag 'Visual Studio Code.app' from Downloads to Applications" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/6d9916ed-fde6-4272-b325-f406808abc49">

### 2. Install Python extensions
In the Extensions page (left sidebar, icon looks like 4 squares), search `python`

![Search Python in Extensions](https://github.com/spacemedicinelab/public-wiki/assets/14019905/0ce2da81-a2c2-42c2-b3a9-1ff68b5445d8)

Install the first one, which should be the latest official `Python` extension published by Microsoft.\
Also install the extension `Pylance`.

![Install "Pylance" extension](https://github.com/spacemedicinelab/public-wiki/assets/14019905/5cadfcd3-3ac4-45c1-83da-b35de325dcc4)


### 3. Install Jupyter Notebook extensions
Search `Jupyter` in Extensions, install the first one which should also be the official extension pack published by Microsoft.
This includes 4 extensions.

![Search Jupyter in Extensions](https://github.com/spacemedicinelab/public-wiki/assets/14019905/82b8523e-f84f-457b-af84-890d47a418b5)

### 4. Open project in VS Code
Go back to the home page or the 1st tab "Explorer" on the sidebar, open the project folder
(or the folder containing the `.ipynb` notebook that you are intended to edit/run, create a separate folder if you haven't already):

<img width="597" alt="Use 'Open Folder' to find and open the project folder" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/ef1a7aa1-d63e-4116-ab43-a72074ef2dd2">

### 5. Change Python kernel
Open your notebook file `.ipynb` and select the python kernel to use (you'll need to do this each time you open a new notebook...)

![Select Kernel](https://github.com/spacemedicinelab/public-wiki/assets/14019905/26e0e4cb-3300-47f8-8000-32e1b9213d49)

Click "Select Kernel" and go through the menu like this:

- Select Another Kernel...
  - **Python Environments**...
    - `py-11` (Python 3.11.0) ←⎯ _the conda environment (`py-11` or `hbot-dev`) we created in the previous step [Set up Conda Environment](Set-up-Conda-Environment)_

If the kernel is changed successfully, you should see the name of the conda environment and its Python version in place of "Select Kernel".

### [FIN] Run Python code blocks
Now you should be able to run the code by clicking the `⏩ Run All` or the ▶️ button in each cell.

![Run All](https://github.com/spacemedicinelab/public-wiki/assets/14019905/eccb6cc4-848b-441b-a84b-47ec280285e0)

The two ▶️ buttons at the top right corner are also useful to know: "run all the code above this point" and "run all the code after this point."

![Execute cell in VSCode](https://github.com/spacemedicinelab/public-wiki/assets/14019905/d8e440d1-a8be-49ab-997d-c8c1bd3554e2)

If the code ran without errors, you should see a green checkmark at the bottom of the cell (and how long did it take to run that block of code) `✅ 4.5s`