:book: (ES)

# Bienvenidos a la wiki de ERROR-404_Proyecto_3S

En este proyecto simulamos pedidos de los productos en una cafetería en Python y usaremos PostgreSQL.

---

## ¿Cómo copiarte el repositorio y verlo localmente?

- Desde la terminal creas una carpeta para tener el proyecto: `mkdir cafeteria`

- Ingresas dentro de la carpeta: `de cafeteria`

- Te clonas el repositorio: `git clone https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S.git .`

- Ya tenes el repositorio localmente en tu computadora. Recordá que debes crear la **base de datos**.

 

---

## ¿Cómo están organizados los archivos?

```
__init__.py
connection.py
main.py
product.py
product_dao.py
```

### __init__.py


### connection.py


### main.py


### product.py

Es la clase **Producto**, que tiene de atributos:

- idproducto

- nombre

- precio

Dichos atributos corresponden a los que tenemos en la tabla de la **Base de datos**

La clase también tiene los métodos: getters, setters y toString


### product_dao.py
Clase utilizada para acceder a una base de datos Postgres y realizar operaciones CRUD (Crear, Leer, Actualizar y Eliminar) sobre Productos.
Contiene los métodos de clase seleccionar, insertar, actualizar y eliminar correspondientes a las operaciones CRUD.


---

## UML

![image](https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S/assets/72580574/76caa729-235b-4aed-ac3f-9ba623ea9860)


---