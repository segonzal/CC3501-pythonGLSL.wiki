# Trabajo Práctico GLSL

Esta aplicación tendrá sólo un objetivo: dibujar en pantalla un cubo que puede ser rotado.

1. Iniciaremos implementando la ventana, que aparesca al iniciar nuestra aplicación y que podamos cerrarla.
2. Agregaremos el soporte para OpenGL y lo usaremos para asignar un color de fondo.
3. Escribiremos un Shader sencillo en GLSL
4. Compilaremos y haremos uso de Shaders para dibujar un triángulo.
5. Aplicaremos transformaciones lineales para mover nuestro dibujo.
6. Terminaremos extendiendo nuestro modelo para dibujar un cubo.

## Iniciando la ventana

Por fines pedagógicos vamos a forzar el patrón de diseño **Modelo-Vista-Controlador** y haremos claro su uso en el ciclo principal de la aplicación en las etapas de **inicialización**, **actualización** y **cierre**.

```
iniciar_Modelo()
iniciar_Vista()
iniciar_Controlador()

run = True
while run:
    actualizar_Modelo()
    actualizar_Vista()
    actualizar_Controlador()

    run = chequear_cierre()

cerrar_Modelo()
cerrar_Vista()
cerrar_Controlador()
```

Vamos a ver en detalle cada una de estas etapas e implementar lo necesario para hacerlas funcionar.

### Inicialización
***

El ciclo principal es el corazón de nuestra aplicación, pero antes de empezar de trabajar con el MVC debemos prepararlos para operar. Esto ocurre en la fase de inicialización, cargaremos aquellas librerías que lo necesiten y los assets que usaremos.

**Modelo**

**Vista**

**Controlador**

### Actualización
***
### Cierre
***

## Iniciando OpenGL

## Usando GLSL

## Compilando y usando Shaders

## Movimientos de cámara

## Dibujando un cubo