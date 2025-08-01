#  Modelado Entidad-Relación (DER) – Scripts SQL

Este repositorio contiene scripts SQL para crear las bases de datos de cinco contextos distintos modelados con diagramas entidad-relación (DER).

Los scripts están listos para ejecutarse en **DBeaver** o cualquier cliente de MySQL/MariaDB.

---

## 🧱 Estructura del Proyecto

```bash
scripts/
├── agencia_viajes.sql
├── servicio_domicilio.sql
├── tienda_videojuegos.sql
├── pasteleria.sql
└── gestion_proyectos.sql
```


Cada archivo representa un contexto distinto con su propia base de datos, tablas, claves primarias y relaciones entre entidades.

---

## 🛠 Requisitos

- MySQL o MariaDB instalado (local o remoto)
- DBeaver (cliente recomendado)
- Usuario con permisos para crear bases de datos

---

##  Instrucciones para ejecutar los scripts

### 1. Conectar a tu servidor desde DBeaver

- Abre DBeaver
- Ve a `Archivo > Nueva conexión`
- Selecciona `MySQL` o `MariaDB` según tu caso
- Ingresa los datos de conexión (host, puerto, usuario, contraseña)
- Finaliza y conéctate

### 2. Ejecutar un script

- Haz clic derecho en la conexión → `SQL Editor > Nueva pestaña SQL`
- Abre el archivo deseado desde `scripts_sql/` o pégalo directamente
- Ejecuta todo el script con `Ctrl + A` → `Ctrl + Enter` o botón ▶️
- Esto creará la base de datos y sus tablas

### 3. Verificar las tablas

- Refresca tu conexión en DBeaver (`F5` o clic derecho → `Refresh`)
- Navega hasta la base de datos creada y expande `Tables`

---

##  Contextos incluidos

###  Contexto 16 – Agencia de Viajes
- Entidades: Cliente, Paquete, Reserva
- Un cliente puede realizar muchas reservas
- Una reserva está asociada a un paquete

###  Contexto 17 – Servicios a Domicilio
- Entidades: Cliente, Pedido, Repartidor
- Un cliente hace pedidos
- Un repartidor entrega pedidos

###  Contexto 18 – Tienda de Videojuegos
- Entidades: Cliente, Compra, Producto, Categoría
- Compra incluye varios productos
- Un producto pertenece a una categoría

###  Contexto 19 – Pastelería
- Entidades: Cliente, Pedido, Producto
- Relación muchos a muchos entre pedidos y productos

###  Contexto 20 – Gestión de Proyectos y Tareas
- Entidades: Proyecto, Empleado, Tarea
- Un empleado puede gestionar proyectos y tareas
- Las tareas pertenecen a proyectos

---

##  Créditos

Modelado, scripts y documentación realizados para fines académicos y prácticos.  
Puedes usar estos ejemplos para aprender, practicar o adaptar a tus propios proyectos.

---

## 📝 Licencia

MIT – Puedes usar y modificar libremente.
