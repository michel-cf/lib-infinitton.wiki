# Dev commands

Release to Pypi:

`python setup.py sdist` to create release package.

`twine upload dist/*` to upload to Pypi.


Generate documentation page:

`pdoc --html libinfinitton.py --force`