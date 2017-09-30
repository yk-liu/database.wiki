# find folder that is one level up

https://stackoverflow.com/questions/27844088/python-get-directory-two-levels-up

# find bottom folder

```python
for dirName, subdirList, fileList in os.walk(rootDir):
    if not subdirList:
        # do stuff
```


# iter tree level order

```python
for i in tree.iterchildren()
    if ... :
        # do stuff
    elif child.tag not in ("v", "i", "r", "incar", "kpoints", "atominfo", "calculation"):
        t[child.tag] = get_vasprunxml(child)
```