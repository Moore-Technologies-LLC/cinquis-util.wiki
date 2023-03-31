# Python Virtual Environment
## Setup for Linux Desktop
### Steps
1. make a test directory i.e. mkdir vtestdir
```
mkdir vtestdir
```
2. cd to new directory and enter: 
```
python -m venv venv
```
3. activate venv by entering: 
```
source venv/bin/activate
```
4. next list packages to verify it's empty
```
pip list
```

![image](https://user-images.githubusercontent.com/96390601/227734591-e887f0c1-f99b-44df-9f88-47804d92b3a7.png)

5. install new package with pip, enter: pip install some-package

![image](https://user-images.githubusercontent.com/96390601/227734616-f52d1f17-bc9b-4e34-9f8c-a838617cb4db.png)

6. remove the virtual environment by entering: deactivate

![image](https://user-images.githubusercontent.com/96390601/227734680-e5409aa9-7f22-4b0b-956c-b3f140d3dfd1.png)

### References
Python venv: How To Create, Activate, Deactivate, And Delete. (2020, December 13). Python Land. https://python.land/virtual-environments/virtualenv
