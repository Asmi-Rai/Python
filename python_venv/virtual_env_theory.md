# Virtual Environment
A virtual environment is a toll used to isolate specific Python environments on a single machine, allowing you to work on multiple projects with different dependencies and packages without conflict. This can be especially useful when working on projects that have conflicting packages version or packages that are not compatible with each other

To create virtual env in Python, we can use the venv module that comes with Python. Here's an example of how to create a virtual environment and activate it:


**create a virtual environment**
```
python -m venv myenv
```

**Activate the virtual environment** 
```
.\myenv\Scripts\Activate.ps1
```
After activation, your prompt will change to show that you are now working in the active environment:
**Result**
![Result after activating venv](output_img/image.png)

## Install Packages
Once your virtual environment is activated, you can install any packages in it of any version, using pip. 
**Installing cowsay package**
![Package Installation result](output_img/image-1.png)

creating a test.py file that imports the package outside virtual environment
```python
import cowsay
cowsay.cow("Good morning!")
```
running the run test.py in myenv
Output
![Output of test.py](output_img/image-2.png)

**Deactivating the virtual environment**
```
deactivate
```

Running the test.py outside the venv raises error as cowsay was installed only inside the vitrual env
![Case when test,py is run outside venv](output_img/image-3.png)

**Delete virtual environment**
C:\Users\Your Name> rmdir /s /q myenv