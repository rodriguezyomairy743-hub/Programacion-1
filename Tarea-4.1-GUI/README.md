# Tarea 4.1 – GUI

**Materia:** Fundamentos de Programación (Java)
**Estudiante:** Yomairy Mercedes
**Matrícula:** 2026-0084
**Institución:** ITLA

## Descripción
Formulario gráfico hecho con Java Swing en Apache NetBeans que captura y presenta los datos de un participante: matrícula, nombres, apellidos y cuatrimestre cursado.

El proyecto separa la interfaz de la lógica: la ventana solo muestra y recoge datos, y la clase `ProcesarDatos` se encarga de guardarlos y presentarlos.

## Estructura del proyecto
```
Tarea4.1_GUI/
├── src/
│   └── principal/
│       ├── InterfazParticipante.java   (JFrame con la interfaz)
│       └── ProcesarDatos.java          (clase de procesamiento)
└── README.md
```

## Cómo funciona
- **ProcesarDatos:** tiene atributos privados (encapsulamiento), el método `capturarDatos(...)` para guardarlos y `presentarDatos()` que los devuelve como `String`.
- **InterfazParticipante:** contiene 4 `JTextField` con sus `JLabel` y los botones **Capturar** y **Presentar**.
  - **Capturar:** lee los campos y llama a `capturarDatos()`.
  - **Presentar:** llama a `presentarDatos()` y muestra el resultado con `JOptionPane.showMessageDialog()`.

## Cómo ejecutarlo
1. Abrir el proyecto en Apache NetBeans.
2. Abrir `InterfazParticipante.java`.
3. Ejecutar con **Shift + F6**.

## Capturas
![Formulario vacío](capturas/formulario_vacio.png)
![Formulario lleno](capturas/formulario_lleno.png)
![Datos capturados](capturas/capturar.png)
![Datos presentados](capturas/presentar.png)
