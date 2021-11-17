# Uso de Git y GitHub
![](https://i.postimg.cc/3rZJ7ngF/Git-Hub-Branches.png)

## Metodología de cambios
* Crear una rama de cambio y posicionarse en ella: git checkout -b 'cambio'
* Guardar localmente luego de hacer los cambios: git add [] git commit
* Subir los cambios a una rama remota: git push origin cambio
* Hacer pull request y esperar por confirmación
* Hacer merge en main:
-caso 1, sin conflictos
-caso 2, conflictos:
1. git pull origin main
2. resolver conflictos en cada archivo
3. git push origin cambio
4. intentar merge con main nuevamente

* Volver a master, y eliminar la rama extra una vez se termina:
1. git checkout master
1. git branch -D cambio
* Hacer pull a main para actualizar master: git pull origin main

## Nomenclatura
Prefijo de tres letras según el tipo de cambio
* Rama para agregar información o líneas menores: insNombreDescriptivo (insert)
* Rama para modificar código existente: updNombreDescriptivo (update)
* Rama para desarrollar una característica nueva: crtNombreDescriptivo (create)
* Rama para desarrollar una característica existente: devNombreDescriptivo (develop)
* Rama para eliminar código: delNombreDescriptivo (delete)
* Rama para arreglar errores: fixNombreDescriptivo (fix)

El nombre descriptivo es de preferentemente una palabra y como máximo 3. El prefijo se escribe en minúscula y el nombre en CamelCase.