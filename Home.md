# Taller: Construcción y Control de Componentes GUI

## Objetivo
Que el estudiante identifique, configure y manipule componentes GUI (**Button, Label, TextBox y otros**), entendiendo sus propiedades, eventos e inter-relación en una interfaz gráfica.

---

## Parte 1: Exploración y Socialización (Ampliada)

1. **Trabajo en parejas.**  
2. Los estudiantes deben **buscar en (bootstrap)[https://getbootstrap.com/docs/5.3/components/buttons/] (o investigar en línea)** otros **8 a 10 componentes GUI** diferentes a Button, Label y TextBox.  
   Ejemplos:  
   - CheckBox  
   - RadioButton  
   - ComboBox  
   - ListBox  
   - PictureBox  
   - ProgressBar  
   - DateTimePicker  
   - MenuStrip  
   - DataGridView  
   - TrackBar  
3. Elaborar una **lista en su cuaderno** con:  
   - Nombre del componente.  
   - Breve descripción de su uso principal.  
   - Un ejemplo práctico donde podría utilizarse.  

**Producto esperado**: Una lista de 8–10 componentes con su función básica y aplicación práctica.

---

## Parte 2: Ejercicio Guiado

En **Visual Studio** o en un entorno web simple (HTML/JS), cada estudiante debe:

1. **Crear un formulario** con:
   - Un `Label` que muestre: **“Ingrese su nombre”**  
   - Un `TextBox` para capturar el nombre  
   - Un `Button` con el texto **“Saludar”**  

2. **Configurar propiedades**:
   - Cambiar el `fontSize` y `color` del Label.  
   - Definir un `placeholder` en el TextBox.  
   - Ajustar el tamaño del Button (`width`, `height`).  

3. **Agregar eventos**:
   - Al hacer **clic en el Button**, el Label debe actualizarse y mostrar:  
     `"Hola, [nombre ingresado]"`  
   - Si el TextBox está vacío, el Button debe **deshabilitarse**.  

**Producto esperado**: Una interfaz funcional que reaccione a la entrada del usuario.

---

## Parte 3: Retos de Inter-relación

Ahora deberán aplicar la **interrelación de componentes**. Se asignan retos prácticos:

- **Reto A**: Agregar un botón **“Limpiar”** que borre el TextBox y restablezca el Label.  
- **Reto B**: Al mover el mouse sobre el botón “Saludar”, el **color del botón** debe cambiar temporalmente.  
- **Reto C (avanzado)**: Crear un **contador interactivo** con dos botones (“+1” y “-1”) y un Label que muestre el valor.  

**Producto esperado**: Código funcionando que evidencie la comunicación entre **Button, Label y TextBox**.

---

## Parte 4: Reflexión y Cierre

En plenaria:

1. **Discutir**: ¿qué diferencias notaron entre trabajar solo con propiedades estáticas y con eventos?  
2. **Responder**: ¿por qué es importante la interrelación entre componentes para crear aplicaciones más útiles?  
3. Cada estudiante escribe en una tarjeta:  
   - Un concepto que entendió bien.  
   - Algo que aún debe practicar más.  

---
