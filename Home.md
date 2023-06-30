# :book:Bienvenidos a la wiki de ERROR-404_Proyecto_3S:book:

En este proyecto simulamos pedidos de los productos en una <img width="30" height="30" src="https://img.icons8.com/external-photo3ideastudio-lineal-color-photo3ideastudio/30/external-cafeteria-cholesterol-photo3ideastudio-lineal-color-photo3ideastudio.png" alt="productos de cafeteria"/> **cafetería** en<img width="30" height="30" src="https://img.icons8.com/color/30/python--v1.png" alt="python"/> **Python** (lenguaje de programación) y usaremos <img width="30" height="30" src="https://img.icons8.com/color/30/postgreesql.png" alt="postgreesql"/> **Postgreql**(base de datos).

---

## :book:¿Cómo copiarte el repositorio y verlo localmente?:book:

- Desde la terminal creas una carpeta para tener el proyecto: `mkdir cafeteria`

- Ingresas dentro de la carpeta: `de cafeteria`

- Te clonas el repositorio: `git clone https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S.git .`

- Ya tenes el repositorio localmente en tu computadora. Recordá que debes crear la **base de datos**.

 

---

## :book:  ¿Cómo están organizados los archivos?

```
>cafeteria
   connection.py
   product.py
   product_dao.py
   sistema.py
   main.py
.gitignore
README.md
```


### connection.py


### product.py

Es la clase **Producto**, que tiene de atributos:

- idproducto

- nombre

- precio

Dichos atributos corresponden a los que tenemos en la tabla de la **Base de datos**

La clase también tiene los métodos: getters, setters y toString


### product_dao.py

Clase utilizada para acceder a una base de datos **Postgresql** y realizar operaciones **CRUD** (CREATE-Crear-, READ-Leer-, UPDATE-Actualizar- y DELETE-Eliminar-) sobre Productos.

Contiene los métodos de clase: seleccionar, insertar, actualizar y eliminar correspondientes a las operaciones CRUD.

### sistema.py



Se crearon 2 nuevos métodos:

1. **acerca_de**: muestra los integrantes del equipo que participaron en el proyecto. Alumnos de la Tecnicatura Universitaria en Programación en UNT-FRSR.

2. **salir**: muestra mensaje de salida y sale del programa.
  


### main.py

Se creó el archivo main.py para correr el programa Cafetería. Con los siguientes opciones:
 
 * opción 1: **realizar_pedido**
 * opción 2: **acerca_de**
 * opción 3: **menu_sistema**
 * opción 4: **salir**

---

## :book:UML:book:

El diagrama UML de las clases utilizadas en el proyecto:

![image](https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S/assets/72580574/76caa729-235b-4aed-ac3f-9ba623ea9860)


---