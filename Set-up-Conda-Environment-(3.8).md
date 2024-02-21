Conda is an open-source package management system and environment management system for Python. Essentially, it creates an isolated programming environment in your computer that **resolves dependencies in Python and Python packages**.

### 1. Install Anaconda
Download and install Anaconda: https://www.anaconda.com/download

Anaconda is an all-in-one Python development suite.

### 2. Create conda environment for Python 3.8

Find the folder where project was cloned, right click on to open it in the `Terminal` app:
![right click on the folder to the repo](https://github.com/spacemedicinelab/hbot-analysis-python/assets/14019905/345cf52d-771e-4e7f-8cc9-23d6a6c29ef0)

In the Terminal, run the following command (wait a few minutes to download and install everything):
```sh
conda create --name hbot-dev python==3.8.16 numpy==1.19.5 scipy=1.7.3 notebook=6.4.12
```
If prompted "The following NEW packages will be INSTALLED: ..." `Proceed ([y]/n)?`, enter `y` to continue.

### 3. Switch to the new conda environment
```
conda activate hbot-dev
```
Now you should see the text `(hbot-dev)` in your Terminal like so: 
![conda environment activated](https://github.com/spacemedicinelab/hbot-analysis-python/assets/14019905/5cf826a2-d581-4596-996d-3ee5df52758e)

### 4. Install Python packages
```
pip install -r requirements.txt
```
This will take a couple of minutes...

If you encounter any error, double check if you have the correct conda environment activated --it should say `(hbot-dev)` in your Terminal.
If not, go back to the last step.

After all packages is installed (all dependencies are resolved, no version conflicts), you should see the following message in the Terminal:
```
Successfully installed Bottleneck-1.3.2 ImageHash-4.2.1 Jinja2-2.11.2 MarkupSafe-1.1.1 Pillow-8.0.1 PyCap-1.1.3 PyWavelets-1.1.1 PyYAML-5.4.1 Pygments-2.7.3 Send2Trash-1.5.0 argon2-cffi-20.1.0 astroid-2.9.3 async-generator-1.10 attrs-20.3.0 autopep8-1.6.0 bleach-3.2.1 bokeh-2.3.3 certifi-2020.12.5 cffi-1.14.5 chardet-3.0.4 cycler-0.10.0 decorator-4.4.2 defusedxml-0.6.0 entrypoints-0.3 htmlmin-0.1.12 idna-2.10 importlib-metadata-4.8.1 ipykernel-5.3.4 ipynb-py-convert-0.4.6 ipython-7.19.0 ipywidgets-7.5.1 isort-5.12.0 jedi-0.17.2 joblib-0.17.0 json5-0.9.5 jsonschema-3.2.0 jupyter-client-6.1.7 jupyter-contrib-core-0.3.3 jupyter-contrib-nbextensions-0.5.1 jupyter-core-4.7.0 jupyter-highlight-selected-word-0.2.0 jupyter-latex-envs-1.4.6 jupyter-nbextensions-configurator-0.4.1 jupyterlab-2.2.9 jupyterlab-server-1.2.0 jupyterthemes-0.20.0 kiwisolver-1.3.1 lazy-object-proxy-1.9.0 lesscpy-0.15.0 lxml-4.6.3 matplotlib-3.3.3 mccabe-0.6.1 missingno-0.5.0 multimethod-1.4 nbclient-0.5.1 nbconvert-6.0.7 nbformat-5.0.8 nest-asyncio-1.4.3 networkx-2.6.2 notebook-6.4.5 p2j-1.3.2 pandas-1.1.5 pandas-profiling-3.0.0 pandocfilters-1.4.3 parso-0.7.1 patsy-0.5.2 phik-0.12.0 ply-3.11 prometheus-client-0.9.0 prompt-toolkit-3.0.8 ptyprocess-0.6.0 pycodestyle-2.8.0 pycparser-2.20 pycurl-7.43.0.6 pydantic-1.8.2 pylint-2.12.2 pyparsing-2.4.7 python-dateutil-2.8.1 python-dotenv-0.21.0 pytz-2020.4 pyzmq-20.0.0 requests-2.25.1 scikit-learn-1.0.1 scikit-posthocs-0.6.7 seaborn-0.11.0 semantic-version-2.8.5 six-1.15.0 sqlparse-0.4.1 statsmodels-0.13.2 tangled-up-in-unicode-0.1.0 terminado-0.9.4 testpath-0.4.4 threadpoolctl-2.1.0 toml-0.10.2 tornado-6.1 tqdm-4.62.2 traitlets-5.0.5 urllib3-1.26.2 visions-0.7.1 widgetsnbextension-3.5.1 wrapt-1.13.3 zipp-3.6.0
```

## Next Step
Now you can proceed to the next step in the wiki: [Set up VS Code](https://github.com/spacemedicinelab/hbot-analysis-python/wiki/Set-up-VS-Code).
