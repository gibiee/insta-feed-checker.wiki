### Prepare the environment
`pip install setuptools wheel twine`

### Make a wheel file
`python setup.py sdist bdist_wheel`

- If test in local `pip install -e .` (in setup.py folder)
- Or, `pip install dist/[.whl file]`

### Upload to pypi
`python -m twine upload dist/*`
- username : `__token__`
- password : API token