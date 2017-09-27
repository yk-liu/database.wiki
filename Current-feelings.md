# Pre-writing-my-own-code time
The package `pymatgen` is not mainly designed for processing data despite its minor capability to do so. It's main purpose is to generate a run.

The package `Pymatgen-db` has the absolutely the worst documentation I have ever seen, though mine is no better. 
> Documentation is like sex: when it is good, it is very, very good; and when it is bad, it is better than nothing. 
> -- Dick Brandon

> This documentation is worse than nothing. I would rather read the source code.
> -- Yingkai Liu

After having painfully read the source code of `pymatgen-db`, which is, to be fair, pretty clearly documented. The main functionality I think I need is in `drone.py`. Which is just reading from `vasprun.xml` file, store it in a  `OrderedDict` from python library `collections`, and use `pymongo` package to submit it.

Well, `pymongo` is a well [document](https://api.mongodb.com/python/current/tutorial.html)ed package with [instructions](https://docs.mongodb.com/manual/applications/data-models/) on how to design your data pattern.

Combine the xml reader `xml.etree.elementtree` [package](https://docs.python.org/2/library/xml.etree.elementtree.html), with help from [stack overflow](https://stackoverflow.com/questions/15666169/python-pymongo-how-to-insert-a-new-field-on-an-existing-document-in-mongo-fro) about updating documents, I should be able to write my own code, which hopefully is batter than `pymatgen-db`

