# Instalaciones

## Instalación de Java

Para la instalación de Java, es necesario descargar el JDK (Java Development Kit) ya que contiene todas las herramientas para poder compilar los desarrollos, asi como el JRE (Java Runtime Environment) para que pueda ejecturarse sin problema alguno.

> A la fecha de la creación de esta Wiki, se trabajó con la versión 24 de Java

Se descarga de la página oficial de [Oracle](https://www.oracle.com/mx/java/technologies/downloads/) y se instala.
Para comprobar la descarga exitosa, se corre el siguiente comando en terminal:

```bash
java --version
```
Devolviendo lo siguiente:

![Resultado de Java](./Imagenes/Instalaciones_1.png)

## Git

Git es un programa que permite el control de versiones dentro de un ambiente de desarrollo.
Este puede ser descargado desde su [sitio oficial](https://git-scm.com/) dentro de cualquier equipo de computo que lo requiera.

Para comprobar la instalacion exitosa, se utiliza el siguiente comando:

```bash
git --version
```

Devolviendo lo siguiente:

![Resultado de Git](./Imagenes/Instalaciones_2.png)

## Cmder

> Esta instalación es para poder trabajar con una terminal de Linux dentro de un ambiente de Windows

Se puede descargar esta terminal desde su [sitio oficial](https://cmder.app/)

Una vez descargado, se descomprime y se copia la carpeta completa en `C:\User\User_Name\AppData\Local\`.

Posteriormete se procede a usar <kbd>⊞ Windows key</kbd> + <kbd>R</kbd> y correr el siguiente comando `shell:programs`.

Una vez ahi, crear el acceso directo a `C:\User\User_Name\AppData\Local\cmder\Cmder.exe` y deberia aparecer en nuestro menú de inicio.