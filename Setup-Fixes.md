## Caso 1

Home con espacios o caracteres especiales

### Fix

<a href="https://github.com/ContinuumIO/anaconda-issues/issues/10226">anaconda-issues</a>

## Caso 2

El antivirus borraba (ponía en cuarentena) silenciosamente el ejecutable de jupyter después de instalar el ambiente

### Fix

Una consideración general: Avast antivirus puede poner python.exe en cuarentena de modo silencioso luego de creado un ambiente. Concretamente el problema es corriendo Avast en modo silencioso, imagino que también pasará en modo "ruidoso", pero al menos uno se entera. Esto me costó un horror encontrarlo y sería bueno tenerlo presente no solo para Geopandas sino para Windows en general. 

<a href="https://github.com/ContinuumIO/anaconda-issues/issues/8266#issuecomment-368414798">anaconda-issues</a>

## Caso 3

Please install Node.js and npm before continuing installation. You may be able to install Node.js from your package manager, from conda, or directly from the Node.js website (https://nodejs.org).

### Fix

Instalarlo desde https://nodejs.org

o

Linux:

<code>sudo apt update</code>

<code>sudo apt install nodejs</code>

<code>nodejs -v</code>

<code>sudo apt install npm</code>