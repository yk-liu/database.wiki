# menu
* [Pre-writing-my-own-code time](https://github.com/yk-liu/database/wiki/Current-feelings#pre-writing-my-own-code-time)
* [First code](https://github.com/yk-liu/database/wiki/Current-feelings#First-code)

# Pre-writing-my-own-code time
The package `pymatgen` is not mainly designed for processing data despite its minor capability to do so. It's main purpose is to generate a run.

After having painfully read the source code of `pymatgen-db`, which is, to be fair, pretty clearly documented. The main functionality I think I need is in `drone.py`. Which is just reading from `vasprun.xml` file, store it in a  `OrderedDict` from python library `collections`, and use `pymongo` package to submit it.

Well, `pymongo` is a well [document](https://api.mongodb.com/python/current/tutorial.html)ed package with [instructions](https://docs.mongodb.com/manual/applications/data-models/) on how to design your data pattern.

Combine the xml reader `xml.etree.elementtree` [package](https://docs.python.org/2/library/xml.etree.elementtree.html), with help from [stack overflow](https://stackoverflow.com/questions/15666169/python-pymongo-how-to-insert-a-new-field-on-an-existing-document-in-mongo-fro) about updating documents, I should be able to write my own code, which hopefully is batter than `pymatgen-db`

## code from pymatgen
```python

    def _parse_params(self, elem):
        params = {}
        for c in elem:
            name = c.attrib.get("name")
            if c.tag not in ("i", "v"):
                p = self._parse_params(c)
                if name == "response functions":
                    # Delete duplicate fields from "response functions",
                    # which overrides the values in the root params.
                    p = {k: v for k, v in p.items() if k not in params}
                params.update(p)
            else:
                ptype = c.attrib.get("type")
                val = c.text.strip() if c.text else ""
                if c.tag == "i":
                    params[name] = _parse_parameters(ptype, val)
                else:
                    params[name] = _parse_v_parameters(ptype, val,
                                                       self.filename, name)
        elem.clear()
        return Incar(params)
```

# First code
[Here](https://stackoverflow.com/questions/16547643/convert-a-list-of-delimited-strings-to-a-tree-nested-dict-using-python) is the inspiration of my first version of reading from a xml file which is a basically a tree.

My version version of code
```python
s = \
    """
    <modeling>
     <incar>
      <i name = "aihd"> 
      </i>
     </incar>
     <kpoints>
      <generation>
       <vvv>
        <v>
        </v>
       </vvv>
      </generation>
      <varray>
       <v>
       </v>
      </varray>
     </kpoints>
    </modeling>
    """

from lxml import etree

doc = etree.fromstring(s)


def get_stru(set):
    t = {}
    for child in set.iterchildren():
        print(child.tag)
        t.setdefault(child.tag, {})
        d = t
        print(d)
        if child.tag not in ("v", "i", "r"):
            d = d[child.tag]
            t[child.tag] = get_stru(child)
        else:
            print("you should assign value like the following")
            if child.tag == "i":
                t[child.attrib.get('name')] = "tagv"
            if child.tag == "v":
                t[child.tag] = "v"

    return t


print(get_stru(doc))

```


