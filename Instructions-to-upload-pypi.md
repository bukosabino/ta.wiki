## Instructions to update pypi

1. git tag 0.1.4 -m "tag description"
2. git push --tags origin master
3. Edit 'version' and 'download_url' in setup.py
4. python setup.py sdist upload -r pypi

#### Notes:

https://geekytheory.com/como-subir-tu-propio-paquete-a-pypi