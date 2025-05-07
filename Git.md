# Uso de Git

Primeramente se debe configurar git, para ello con los siguientes comandos:

```bash
git config --global user.name "John Doe"
git config --global user.email "johndoe@email.com"
```

Para revisar los datos guardados, se puede utilizar el siguiente comando:

```bash
git config --global --list
```

De igual manera se puede editar la configuracion directamente utilizando:

```bash
git config --global -e
```

> Para hacer la configuración de manera local, quitar la bandera `--global`

Esto permitirá identificar al dueño de los commits.

## Inicializar el reposito

Utilizar el siguiente comando dentro del directorio en el que se va a trabajar.

```bash
git init
```

Posteriormente se puede trabajar sin problema alguno dentro de este sitio.

Una vez generados nuevos archivos, se pueden agrar dichos cambios con:

```bash
# En caso de querer agregar un solo archivo
git add [filename]
# En caso de querer agregar todo usar:
git add .
```

Una vez agrados los mensajes, se puede realizar el commit con el siguiente comando:

```bash
git commit -m "Escribir un mensaje aqui"
```

Esto permitirá identificar el commit y saber a grandes rasgos que se hizo.

En caso de que solo se trate de modificaciones, se puede simplemtente hacer el commit con el siguiente comando:

```bash
git commit -am "Escribir un mensaje aqui"
```
