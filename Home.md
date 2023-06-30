# :book:  Bienvenidos a la wiki de ERROR-404_Proyecto_3S

En este proyecto simulamos pedidos de los productos en una cafetería en Python y usaremos PostgreSQL.

---

## :book:   ¿Cómo copiarte el repositorio y verlo localmente?

- Desde la terminal creas una carpeta para tener el proyecto: `mkdir cafeteria`

- Ingresas dentro de la carpeta: `de cafeteria`

- Te clonas el repositorio: `git clone https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S.git .`

- Ya tenes el repositorio localmente en tu computadora. Recordá que debes crear la **base de datos**.

 

---

## :book:  ¿Cómo están organizados los archivos?

```
>connection
   __init__.py
   connection.py
   product.py
   product_dao.py
   sistema.py
   main.py
.gitignore
README.md
```

### __init__.py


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
 acerca_de : Muestra los integrantes del equipo que participaron en el proyecto. Alumnos de la Tecnicatura Universitaria en Programación. 
 salir : Muestra mensaje de salida y sale del programa.
 def acerca_de(self):
![image](https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S/assets/77640142/f66a531f-987e-4f76-b075-752b9ed1fabc)


### main.py
---

## :book: UML

El diagrama UML de las clases

![image](https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S/assets/72580574/76caa729-235b-4aed-ac3f-9ba623ea9860)


---