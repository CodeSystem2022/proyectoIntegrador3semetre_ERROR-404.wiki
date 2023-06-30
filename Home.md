# <img width="48" height="48" src="https://img.icons8.com/emoji/48/blue-book.png" alt="blue-book"/> Bienvenidos a la wiki de ERROR-404_Proyecto_3S

En este proyecto simulamos pedidos de los productos en una <img width="30" height="30" src="https://img.icons8.com/external-photo3ideastudio-lineal-color-photo3ideastudio/30/external-cafeteria-cholesterol-photo3ideastudio-lineal-color-photo3ideastudio.png" alt="productos de cafeteria"/> **cafetería** en<img width="30" height="30" src="https://img.icons8.com/color/30/python--v1.png" alt="python"/> **Python** (lenguaje de programación) y usaremos <img width="30" height="30" src="https://img.icons8.com/color/30/postgreesql.png" alt="postgreesql"/> **Postgreql**(base de datos).

---

##  <img width="30" height="30" src="https://img.icons8.com/emoji/30/green-book.png" alt="green-book"/> ¿Cómo copiarte el repositorio y verlo localmente?

- Desde la terminal creas una carpeta para tener el proyecto: `mkdir cafeteria`

- Ingresas dentro de la carpeta: `de cafeteria`

- Te clonas el repositorio: `git clone https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S.git .`

- Ya tenes el repositorio localmente en tu computadora. Recordá que debes crear la **base de datos**.

 

---

##  <img width="30" height="30" src="https://img.icons8.com/emoji/30/green-book.png" alt="green-book"/> ¿Cómo están organizados los archivos?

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

---

### connection.py

Para obtener la conexión con la base de datos.

Tiene como atributos los datos necesarios para la conexión a la base de datos:

- **_DATABASE**, el nombre de la base de datos

- **_USERNAME**, el usuario de la base de datos

- **_PASSWORD**, la contraseña, 

- **_DB_PORT**, el puerto

- **_HOST**, el host

- **_conexion**, la conexión 

- **_cursor**, el cursor.

Y los métodos:

- **obtenerConexion**

- **obtenerCursor**

---

### product.py

Es la clase **Producto**, que tiene de atributos:

- idproducto

- nombre

- precio

Dichos atributos corresponden a los que tenemos en la tabla de la **Base de datos**

La clase también tiene los métodos: getters, setters y toString

---

### product_dao.py

Clase utilizada para acceder a una base de datos **Postgresql** y realizar operaciones **CRUD**, sobre Productos:

- **CREATE** (crear)

- **READ** (leer)

- **UPDATE** (actualizar)

- **DELETE** (eliminar) 

Contiene los métodos de clase: seleccionar, insertar, actualizar y eliminar correspondientes a las operaciones CRUD. Aunque en este MVP solo implementamos los métodos: seleccionar e insertar, quedando pendientes como funcionalidad a agregar: actualizar y eliminar (dejamos comentadas ya ambos métodos para su posterior implementación).

---

### sistema.py

Una única clase **banner**, con los siguientes métodos:

- **mostrar_banner**

- **mostrar_menu**, con las opciones de: 

1. **Realizar pedido**: muestra la lista de los productos disponibles con sus precios, permite ir ingresando los productos en el pedido, muestra el pedido completo y realiza el pago. 

2. **Acerca de**: muestra los integrantes del equipo que participaron en el proyecto. Alumnos de la Tecnicatura Universitaria en Programación en UNT-FRSR. 

3. **Administrar productos**: para agregar nuevos productos  y ampliar los productos a vender en la cafetería 

4. **Salir**: muestra mensaje de salida y sale del programa. 

Las cuales invocan cada una a sus respectivas funciones para hacer la opción de menú elegida.



  
---

### main.py

Se creó el archivo main.py para correr el programa Cafetería, con los siguientes opciones:
 
 - opción 1: **realizar_pedido**

 - opción 2: **acerca_de**

 - opción 3: **menu_sistema**

 - opción 4: **salir**

---

##  <img width="30" height="30" src="https://img.icons8.com/emoji/30/green-book.png" alt="green-book"/> UML

El diagrama UML de las clases utilizadas en el proyecto:

![image](https://github.com/CodeSystem2022/ERROR-404_Proyecto_3S/assets/72580574/76caa729-235b-4aed-ac3f-9ba623ea9860)


---