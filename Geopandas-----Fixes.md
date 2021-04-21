## Caso 1

conda create --yes --name dhdsblend2021_geopandas python=3.7

conda activate dhdsblend2021_geopandas

conda install jupyterlab=2.2.6

conda install -c conda-forge pyproj=2.4.2.post1

conda install -c conda-forge descartes=1.1.0

conda install -c conda-forge geopandas=0.8.1

conda install -c conda-forge geopy=2.0.0


Al abrir una notebook e importar geopandas:

<code>
OSError: could not find or load spatialindex_c-64.dll
</code>

### Fix

https://stackoverflow.com/questions/45901732/could-not-find-or-load-spatialindex-c-dll-in-windows/45970431

Con el entorno activado en la consola:

<code>
pip uninstall rtree
</code>

## Caso 2

