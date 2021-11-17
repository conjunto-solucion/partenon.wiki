# Uso de Git y GitHub
![](https://i.postimg.cc/3rZJ7ngF/Git-Hub-Branches.png)

## Metodología de cambios
1. Crear una rama de cambio y posicionarse en ella: git checkout -b 'cambio'
2. Hacer pull de main antes de trabajar: git pull origin main
3. Guardar y subir:
* git add []
* git commit
* git push origin cambio
* Hacer pull request y esperar por confirmación
* Hacer merge en main:
4. caso 1, sin conflictos
-caso 2, conflictos:
5. git pull origin main
6. resolver conflictos en cada archivo y git push origin cambio
7. intentar merge con main nuevamente

Volver a master, y eliminar la rama extra una vez se termina:
* git checkout master
* git branch -D cambio
8. Hacer pull a main para actualizar master: git pull origin main

## Nomenclatura
Prefijo de tres letras según el tipo de cambio
* Rama para agregar información o líneas menores: **ins**-nombre-descriptivo (insert)
* Rama para modificar código existente: **upd**-nombre-descriptivo (update)
* Rama para desarrollar una característica nueva: **crt**-nombre-descriptivo (create)
* Rama para desarrollar una característica existente: **dev**-nombre-descriptivo (develop)
* Rama para eliminar código: **del**-nombre-descriptivo (delete)
* Rama para arreglar errores: **fix**-nombre-descriptivo (fix)

El nombre descriptivo es de preferentemente una palabra y como máximo 3. Se escribe todo en minúscula separado por - (kebab-case).