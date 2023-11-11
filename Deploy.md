### Prepare the environment
`pip install setuptools wheel twine`

### Make a wheel file
`python setup.py sdist bdist_wheel`

### Upload to pypi
`python -m twine upload dist/*`