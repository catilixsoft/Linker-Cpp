# Linker Cpp

Autor: Catilix Soft
Descripcion: Herramienta para enlazar codigo y librerias para c++ y compila el codigo con g++

Requisitos:
- sistema operativo: Windows (10/11)
- Compilador: `g++` instalado y accesible desde el `PATH`


Instalacion:
- cree una carpeta por ejemplo `C:lkcpp_tool` donde va a colocar el ejecutable `lkcpp.exe`
- cree un PATH nuevo en su computadora en las variables de entorno, en `PATH` y editar
- coloque en el PATH nuevo la ruta de la carpeta que creo y de a aceptar


Uso:
- debe tener una carpeta donde va a estar su proyecto
- puede desarrollar su proyecto donde sea, en VS Code, en Dev-c++, o incluso en el block de notas, pero tiene que compilarlo con `lkcpp` en la terminal
- para que `lkcpp` funcione su proyecto necesita un archivo llamado `lkfile.lkf` donde van a estar las instrucciones para el programa
- para compilar y enlazar abra una terminal y escriba `lkcpp` si ya lo tiene en el PATH, y adelante coloque la ruta de su proyecto
- si no quiere colocar toda la ruta puede simplemente abrir la carpeta del proyecto, abrir una terminal desde ese directorio y escribir `lkcpp .`


flags:

- puede poner la direccion del proyecto o un punto, ejemplo: `lkcpp "C:\\projects\\mi_proyecto"`
- obtener informacion: `lkcpp --info`, a este se le puede agregar otros flags como `ES` para el español, o `EN` para el ingles, tambien funciona en minusculas