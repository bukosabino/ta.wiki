## Instructions to update pypi

0. Edit your code
1. Edit 'version' and 'download_url' in setup.py
2. git tag 0.1.4 -m "tag description"
3. git push --tags origin master
4. python setup.py sdist upload -r pypi

#### Notes:

https://geekytheory.com/como-subir-tu-propio-paquete-a-pypi