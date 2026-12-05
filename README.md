# PetroSafe
Aquí se encuentra alojada la página web estática diseñada para dar a conocer el software "PetroSafe", el cual es una aplicación para celular diseñada para la industria de ingeniería petrolera, enfocada en garantizar la seguridad de los empleados y la automatización de reportes diarios.

# PETROSAFE-HSE

Prototipo web desarrollado para el proyecto integrador **"Soluciones Web de Impacto Real"** de **Ingeniería en Tecnologías Computacionales (ITC)** en la **Universidad Veracruzana (UV — Poza Rica)**.

La plataforma está orientada a contratistas y operaciones industriales/petroleras en Poza Rica para sustituir bitácoras físicas por una gestión digital de seguridad e higiene, enfocada en cuadrillas, validación de Equipo de Protección Personal (EPP), monitoreo preventivo de gas $\text{H}_2\text{S}$ bajo lineamientos de la **NOM-STPS** y trazabilidad de inspecciones.

---

## Características principales

* **Gestor de Seguridad HSE (simulador de estados):** Permite alternar entre tres escenarios (*Estable*, *Preventivo* y *Crítico*) para visualizar concentraciones de $\text{H}_2\text{S}$ en `ppm`, estado de validación de EPP y mensajes de protocolo/riesgo.
* **Pitch y alcance del MVP:** Resume el contexto operativo en Poza Rica, los elementos incluidos en el MVP y los componentes previstos para fases futuras (sensores Modbus/SCADA en tiempo real, app móvil *offline* con sincronización satelital, facturación electrónica y nómina de contratistas).
* **Requerimientos e historias de usuario:** Define perfiles de *User Persona* (*Supervisor HSE* y *Cabo / Operador de Cuadrilla*) y 8 historias de usuario (`HU-01` a `HU-08`) con criterios de aceptación.
* **Arquitectura y Modelo E-R:** Presenta la propuesta de arquitectura en capas (presentación, controladores/seguridad, servicios HSE y persistencia/DAO), base de datos relacional (**MySQL / MariaDB**) y modelo Entidad-Relación en **3FN** (`USUARIOS`, `CUADRILLAS` e `INSPECCIONES_HSE`).
* **Demo CRUD interactiva:** Permite registrar, consultar, editar y eliminar inspecciones en memoria desde el navegador (`Zona`, `Cuadrilla`, `Lectura H2S (ppm)` y `Estado del Reporte`), asignando automáticamente la insignia de riesgo (*Bajo* `< 10 ppm`, *Preventivo* `10–19.9 ppm`, *Crítico* `>= 20 ppm`) y escapando caracteres HTML para prevenir XSS.
* **Seguridad, CMS y conclusiones:** Resume las prácticas de seguridad contempladas (consultas preparadas anti-SQLi, sanitización anti-XSS, contraseñas hasheadas con `bcrypt` / `Argon2` y control de sesiones), aprendizajes de CMS y retos del proyecto.

---

## Estructura del repositorio

```text
.
├── index.html          # O el nombre actual de tu archivo HTML (ej. PetroSafe.html)
├── fondo_PetroSafe.jpg # Imagen de fondo referenciada por la interfaz
└── README.md           # Documentación del proyecto
