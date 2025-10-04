# Océano Vivo - Java JPA

Este proyecto es una aplicación de consola en Java que simula la gestión de un océanográfico. Está desarrollado de manera manual, sin frameworks adicionales como Spring, para demostrar dominio de los fundamentos de Java, JPA e Hibernate.

---

## Objetivo

Gestionar entidades relacionadas con un acuario/océanográfico:

* **Criaturas marinas** (peces, mamíferos, corales…)
* **Especies**
* **Hábitats**
* **Planes de alimentación**

Se implementan las capas de:

* **Modelo** → Clases Java mapeadas con JPA.
* **Persistencia (DAO)** → Acceso a la base de datos con operaciones CRUD hechas a mano.
* **Negocio** → Lógica de ordenación y consultas con `Comparator` y colecciones.
* **Test** → Comprobación de inserciones, búsquedas y listados.

---

## Tecnologías utilizadas

* **Java 17**
* **JPA / Hibernate 6.4**
* **MySQL 8**
* **Maven**
* **Jakarta Persistence** (`jakarta.persistence.*`)

---

## Estructura del proyecto

```
oceano-vivo-java-jpa/
 ├── src/main/java
 │   ├── com.cursogetafe.oceano.modelo     # Entidades JPA (Criatura, Especie, Habitat…)
 │   ├── com.cursogetafe.oceano.persistencia # DAO con operaciones CRUD
 │   ├── com.cursogetafe.oceano.negocio    # Lógica de negocio (comparators, ordenaciones…)
 │   └── com.cursogetafe.oceano.test       # Clases de prueba
 └── resources
     └── META-INF/persistence.xml          # Configuración JPA
```

---

## Funcionalidades implementadas

* **DAO** con operaciones:

  * `insertar(Criatura c)`
  * `buscarPorId(int id)`
  * `actualizar(Criatura c)`
  * `eliminar(int id)`
  * `buscarPorNombre(String nombre)`
  * `contarRegistros()`
  * `buscarEntreFechas(LocalDate inicio, LocalDate fin)`
  * `listarOrdenadoPor(String criterio)`

* **Comparator** para ordenar colecciones:

  * Por nombre de criatura
  * Por fecha de ingreso
  * Por especie o hábitat

* **Tests de integración** que prueban:

  * Insertar nuevas criaturas
  * Listar todas
  * Buscar por ID
  * Eliminar
  * Ordenar resultados

---



## Aprendizajes

Este proyecto demuestra:

* Manejo de **JPA/Hibernate desde cero**
* Creación manual de **DAO** con EntityManager
* Buenas prácticas con **try-with-resources y transacciones**
* Organización en **capas (modelo, persistencia, negocio, test)**
* Uso de **Comparator, TreeSet y colecciones ordenadas**

---

## Próximos pasos

Este proyecto forma parte de una serie en la que implemento **el mismo caso de uso (Océano Vivo)** en distintas tecnologías.

De esta manera, muestro en mi portfolio cómo resuelvo el mismo problema en diferentes entornos.

---

 **Autor:** Nerea
 Proyecto de portfolio – Gestión de Océanográfico
