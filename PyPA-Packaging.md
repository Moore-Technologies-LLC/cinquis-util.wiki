# Python Packaging
## Steps

1. Install build via pip: pip install --upgrade build
2. Verify build was installed using pip list

![image](https://user-images.githubusercontent.com/96390601/227736333-a94a58df-5c8b-4edb-9c3b-874acff02ffd.png)

3. Next run the build tool
```
python -m build
```
**Note:** Its a good idea to remove old builds prior to using the build command.
```
cd dist
rm -R *.*
```
![image](https://user-images.githubusercontent.com/96390601/227736381-299089a0-a335-4feb-b082-a05557c87683.png)

4. **ONLY IF YOU NEED TO** Install twine: 
```
pip install --upgrade twine
```
5. Verify twine was installed using pip list
6. Now you upload to pypi using twine:

```
python -m twine upload --repository pypi dist/*
```

![image](https://user-images.githubusercontent.com/96390601/227737821-6416baa1-9101-4372-86d3-a21cea78a035.png)

### Note: 
The __token__ for username and the pypi-token_value per the referenced instructions don't seem to work for me.  The example above is a manual push from my build environment.

 




### References
Packaging Python Projects — Python Packaging User Guide. (n.d.). Python.Org. Retrieved January 29, 2023, from https://packaging.python.org/en/latest/tutorials/packaging-projects/

Kumar, D. (2018, September 19). Build Your First pip Package. Dzone.Com; DZone. https://dzone.com/articles/executable-package-pip-install