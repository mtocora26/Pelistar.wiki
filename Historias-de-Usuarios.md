# 📌 Requerimientos Funcionales — Pelistar

Esta sección documenta los requerimientos funcionales principales de **Pelistar** junto con sus respectivas historias de usuario, estructuradas para facilitar el desarrollo ágil y centrado en el usuario.

---

## ✅ Lista de Requerimientos y Historias de Usuario

---

### 🔹 Requerimiento 1: Registro de películas y series

**Historia de Usuario HU001**

> **Como** usuario de Pelistar  
> **Quiero** poder agregar una nueva película o serie ingresando su título, género y estado  
> **Para** mantener un catálogo organizado de lo que deseo ver o ya vi

**Criterios de Aceptación:**
- El sistema debe permitir ingresar el título, género, estado y si es favorito.
- El registro debe guardarse de forma persistente (base de datos).
- Se debe validar que el título no esté vacío.

---

### 🔹 Requerimiento 2: Búsqueda de títulos

**Historia de Usuario HU002**

> **Como** usuario  
> **Quiero** buscar películas o series por su nombre  
> **Para** encontrarlas rápidamente dentro de mi colección

**Criterios de Aceptación:**
- El sistema debe ofrecer un campo de búsqueda con autocompletado.
- La búsqueda debe ignorar mayúsculas y minúsculas.
- Los resultados deben mostrarse en tiempo real o al presionar "Buscar".

---

### 🔹 Requerimiento 3: Filtrado por categoría

**Historia de Usuario HU003**

> **Como** usuario  
> **Quiero** filtrar mi catálogo por género y estado (visto/pendiente)  
> **Para** explorar contenido según mis preferencias o necesidades

**Criterios de Aceptación:**
- El sistema debe tener filtros desplegables para género y estado.
- Se debe permitir combinar filtros.
- Al aplicar los filtros, la lista debe actualizarse automáticamente.

---

### 🔹 Requerimiento 4: Gestión de favoritos

**Historia de Usuario HU004**

> **Como** usuario  
> **Quiero** marcar ciertas películas o series como favoritas  
> **Para** acceder más fácilmente a las que más disfruto

**Criterios de Aceptación:**
- Cada título debe tener una opción visual (estrella, botón, etc.) para marcar como favorito.
- Los favoritos deben almacenarse y reflejarse en la interfaz.
- Debe existir un filtro para mostrar solo los favoritos.

---

### 🔹 Requerimiento 5: Edición y eliminación de entradas

**Historia de Usuario HU005**

> **Como** usuario  
> **Quiero** editar o eliminar películas o series del catálogo  
> **Para** mantener mi lista actualizada y libre de errores

**Criterios de Aceptación:**
- Cada título debe tener botones de "Editar" y "Eliminar".
- Al editar, se debe mostrar un formulario con los datos actuales.
- Al eliminar, se debe pedir confirmación antes de borrar definitivamente.

---

## 🗂️ Tabla Resumen

| ID     | Requerimiento                        | Historia de Usuario | Estado     | Prioridad |
|--------|--------------------------------------|----------------------|------------|-----------|
| HU001  | Registro de películas y series       | Agregar títulos      | ✅ Completado | Alta      |
| HU002  | Búsqueda de títulos                  | Buscar por nombre    | ⏳ En desarrollo | Alta  |
| HU003  | Filtro por categoría                 | Filtrar por género y estado | ❌ Pendiente | Media  |
| HU004  | Marcar favoritos                     | Gestionar favoritos  | ❌ Pendiente | Media     |
| HU005  | Editar y eliminar títulos            | Modificar/eliminar entradas | ❌ Pendiente | Alta  |

---

# 🧑‍💼 Historias de Usuario — Proyecto de Aula: *Pelistar*

A continuación, se listan las principales historias de usuario definidas para el desarrollo de la aplicación de escritorio **Pelistar**, desde el enfoque de un ingeniero de sistemas.


| Identificación | Nombre corto             | Descripción                                                                                   |
|----------------|--------------------------|-----------------------------------------------------------------------------------------------|
| [HU001](./HU001.md) | Registrar título         | Como usuario, quiero agregar películas o series con su título, género, estado y favorito, para organizar mi catálogo personal. |
| [HU002](./HU002.md) | Buscar contenido         | Como usuario, quiero buscar títulos por su nombre, para encontrarlos rápidamente dentro de mi colección. |
| [HU003](./HU003.md) | Filtrar catálogo         | Como usuario, quiero filtrar las películas o series por género o estado, para explorar contenido según mis preferencias. |
| [HU004](./HU004.md) | Marcar como favorito     | Como usuario, quiero marcar ciertos títulos como favoritos, para acceder más fácilmente a los que más disfruto. |
| [HU005](./HU005.md) | Editar y eliminar título | Como usuario, quiero editar o eliminar películas o series del sistema, para corregir errores o mantener mi lista actualizada. |


