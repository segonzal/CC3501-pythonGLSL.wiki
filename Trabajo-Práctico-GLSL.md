# Trabajo Práctico GLSL

Esta aplicación tendrá sólo un objetivo: dibujar en pantalla un cubo que rota.

![Est es una foto, pero el cubo rota. Trust me.](https://github.com/segonzal/CC3501-pythonGLSL/blob/master/wiki_img/trabajopracticoglsl03.png)

1. Iniciaremos implementando la ventana, que aparezca al iniciar nuestra aplicación y que podamos cerrarla.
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

> **Nota**: Python nos permite relajarnos con el cierre. No es necesario que nosotros nos preocupemos por liberar recursos ya que generalmente Python lo hará por nosotros.

### Modelo

En esta etapa no vamos a usar el modelo. Dejaremos declarados los métodos listos para implementarlos en el futuro.

```Python
class Model:
    def __init__(self):
        pass

    def update(self):
        pass

    def close(self):
        pass
```

### Vista

Crear una ventana sin una librería es un trabajo pesado. ¡Por suerte tenemos **pygame**!

Todo lo que necesitamos hacer es pedir a pygame crear una ventana dándole como parámetros el alto y ancho objetivos. Vamos a trabajar con **OpenGL** y debemos hacérselo saber a pygame, esto se logra agregando la flag OPENGL. Además de esta flag vamos a incluir la flag DOUBLEBUF (buffer doble).

Un Double Buffer consiste en dos 'ventanas'. Una ventana está oculta y la usaremos para dibujar sobre ella. La segunda ventana es la que el usuario ve en pantalla. Cada vez que llamamos a `pygame.display.flip` estas ventanas se intercambian.

```Python
class View:
    def __init__(self,(width,height),(fovy,near,far)):
        self.screen = pygame.display.set_mode((width,height),OPENGL | DOUBLEBUF)
        self.fovy_near_far = (fovy,near,far)

    def update(self):
        pygame.display.flip()

    def close(self):
        pass
```

### Controlador

Inicializamos el controlador y de paso iniciamos pygame. Sabemos que Vista también hace uso de pygame, así que debemos iniciar Controlador antes de llamar a Vista.

```Python
class Controller:
    def __init__(self):
        pygame.init()
        self.close_requested = False
```

Agregamos una variable que nos indicará si el usuario pidió cerrar la ventana.

Al actualizar el Controlador revisaremos los eventos de pygame en busca del input del usuario. Para iniciar veremos si el botón de cierre fue clickeado o si se soltó la tecla ESCAPE.

```Python
    def update(self):
        for event in pygame.event.get():
            if event.type == QUIT:
                self.close_requested = True
            if event.type == KEYUP:
                if event.key == K_ESCAPE:
                    self.close_requested = True
```

Este método es llamado para cerrar pygame, liberando los recursos solicitados por Controlador. Una vez que termina de cerrar lo solicitado la aplicación se cierra. Hay que notar que la llamada `sys.exit` cerrará automáticamente la aplicación, deberíamos asegurarnos que esta sea la última llamada del programa completo.

```Python
    def close(self):
        pygame.quit()
        sys.exit()
```

Este método permitirá al ciclo principal determinar cuando el usuario ha solicitado el cierre de la aplicación.

```Python
    def check_close(self):
        return not self.close_requested
```

## Iniciando OpenGL

Antes que nada asignaremos un color de fondo con `glClearColor`. Este color es usado para borrar cualquier dibujo que quede en la ventana de los ciclos anteriores.

A continuación configuraremos OpenGL. Ya que no hemos dibujado nada no lograremos percibir sus efectos.

```Python
glEnable(GL_CULL_FACE)
glCullFace(GL_BACK)
glEnable(GL_DEPTH_TEST)
glDepthFunc(GL_LEQUAL)
```

Repasaremos uno a uno estas llamadas a OpenGL.

* `glEnable(GL_CULL_FACE)` Activa la selección de caras.
* `glCullFace(GL_BACK)` Seleccionamos la cara trasera (sentido del reloj) para eliminar.
* `glEnable(GL_DEPTH_TEST)` Activa el test de profundidad.
* `glDepthFunc(GL_LEQUAL)` El test de profundidad usado es menor o igual.

La selección de caras nos permite reducir el número de elementos en la vista. En figuras cerradas como un cubo no nos sirven las caras internas.

El test de profundidad nos permite determinar que punto está más cerca de la cámara. De no señalarlo los elementos se dibujarían en el orden en que OpenGL los recibe.

Si ya tenemos un punto guardado para ser dibujado y queremos saber si otro punto está antes o después del guardado hacemos la prueba. El test GL_LEQUAL deja pasar los puntos si su valor de profundidad es menor o igual al valor almacenado.

```Python
print 'OpenGL version: %s' % (glGetString(GL_VERSION))
print 'GLSL version: %s' % (glGetString(GL_SHADING_LANGUAGE_VERSION))
```

Estas dos lineas nos permitirán conocer las versiones de OpenGL y GLSL. En caso de error en los Shaders nos será muy útil tener esta información. Los Shaders son muy sensibles a las versiones.

En caso de que permitamos que la ventana cambie de tamaño debemos actualizar la matriz de proyección.
Debemos establecer los planos cercano y lejano y establecer el campo visual. Utilizaremos el frustrum de proyección en perspectiva.

> <p><a href="https://commons.wikimedia.org/wiki/File:ViewFrustum.svg#/media/File:ViewFrustum.svg"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/ViewFrustum.svg/1200px-ViewFrustum.svg.png" alt="ViewFrustum.svg" height=250px></a><br>"<a href="https://commons.wikimedia.org/wiki/File:ViewFrustum.svg#/media/File:ViewFrustum.svg">ViewFrustum</a>" by <a href="//commons.wikimedia.org/wiki/User:MithrandirMage" title="User:MithrandirMage">MithrandirMage</a> - <span class="int-own-work" lang="en">Own work</span>
<a href="//commons.wikimedia.org/wiki/File:Inkscape_Logo.svg" title="File:Inkscape Logo.svg"></a>
This <a href="//en.wikipedia.org/wiki/Vector_images" class="extiw" title="w:Vector images">vector image</a> was created with <a href="//commons.wikimedia.org/wiki/Help:Inkscape" title="Help:Inkscape">Inkscape</a>.. Licensed under <a href="http://creativecommons.org/licenses/by-sa/3.0" title="Creative Commons Attribution-Share Alike 3.0">CC BY-SA 3.0</a> via <a href="https://commons.wikimedia.org/wiki/">Commons</a>.</p>

```Python
    def reshape(self):
        (fovy,near,far) = self.fovy_near_far
        (w,h) = self.screen.get_size()
        glViewport(0,0,w,h)

        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        perspectiveGL(fovy,(w*1.0)/h,near,far)

        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
```

Notemos que usamos llamados a funciones legado de OpenGL. Las últimas versiones de OpenGL y WebGL no traen matrices GL_PROJECTION y GL_MODELVIEW, el usuario tiene el deber de crearlas.

```Python
def perspectiveGL(fovy, aspect, near, far):
    fH = math.tan(fovy/360.0) * math.pi * near
    fW = fH * aspect
    glFrustum(-fW, fW, -fH, fH, near, far)
```

Este método establece la matriz de proyección y es un reemplazo a `gluPerspective` eliminando una dependencia.

El reshape está finalizado, sólo es necesario hacer el llamado cada vez que cambie la resolución de la ventana. En nuestro caso el único llamado necesario es al final de la inicialización de OpenGL.

![Sólo vemos el color de fondo en la ventana.](https://github.com/segonzal/CC3501-pythonGLSL/blob/master/wiki_img/trabajopracticoglsl01.png)

## Usando GLSL

Vamos a construir unos Shader muy básicos. Explicaremos las diferencias entre Vertex y Fragment Shader y los diferentes tipos de variables: `uniforms`, `varyings` y `attributes`.

Para Python es necesario entregarle un String con nuestros shaders, por simplicidad y facilidad para organizarlos, dejaremos los Shaders en archivos aparte. Los shaders no requieren un archivo especial. Trabajaremos con archivos de texto que terminan en `.fs` para el Fragment Shader y `.vs` para el Vertex Shader, pero esta es sólo una convención propia.

### Vertex y Fragment

Reduciendo los conceptos a su fundamento, los Vertex Shader permiten modificar las propiedades de los vértices y los Fragment de los píxeles o colores.

Esta rudimentaria (y un poco equivocada) explicación nos sirve para entender donde modificar para hacer los cambios que buscamos.

Por ejemplo, si buscamos que los colores cambien en el tiempo deberíamos modificar el Fragment Shader. Y si quisiéramos desplazar los vértices en un factor deberíamos trabajar sobre el Vertex Shader.
¿Y si necesitamos hacer brillos y sombras? Debemos saber dónde están los vértices y afectar el color. Es un trabajo conjunto entre ambos Shaders.

Previamente enunciamos que el Fragment Shader trabaja sobre píxeles. Esto no es del todo cierto. Realmente trabaja sobre fragmentos. Tomemos un triángulo de nuestro modelo y divididlo en muchos trozos pequeños. Cada trozo es un fragmento que debe tener un color. El FS trabaja sobre estos elementos.

### Uniforms, Varyings y Attributes

Cada shader es un programa en sí mismo que la tarjeta gráfica ejecuta en paralelo para cada vértice o fragmento de nuestra escena. Como tal necesitamos una forma que estos programas obtengan sus datos desde el programa principal, nuestra aplicación.

Existen tres tipos de datos que se diferencian en su uso.

* **Uniforms**: Son variables que se entregan tanto al VS y FS, son exactamente los mismos valores para cada vértice y fragmento tratado. Podemos considerarlos constantes, pero nuestro programa principal puede cambiar sus valores entre llamados.
* **Attributes**: Son variables que sólo puede utilizar el Vertex Shader. Para el programa principal suelen ser listas de elementos. En la tarjeta gráfica cada vértice recibe uno de estos elementos, es decir si somos el vértice `i`, recibiremos todos los atributos `i`.
* **Varying**: Estas variables son especiales, sirven para sacar valores del Vertex Shader y enviárselos al Fragment Shader. Por ejemplo, supongamos que recibimos una posición como attribute en el VS y queremos que el FS la utilice, ¡se lo entregamos como un varying!

### Vertex Shader

La primera linea del shader nos indica la versión de GLSL que corresponde al código escrito. En este caso la versión 1.2.

```C
#version 120
```

Luego declaramos los argumentos de entrada y salida. Los modelos con los que trabajaremos tienen tres parámetros importantes por vértice: una posición, un color y su normal.

```C
attribute vec3 position;
attribute vec4 color;
attribute vec3 normal;
```

Notar que el tipo de estos elementos son vectores de 3 componentes, a excepción del color que es de 4.

Luego, señalamos los argumentos de salida del vertex que serán entradas del fragment.

```C
varying vec4 myColor;
varying vec3 myNormal;
varying vec3 myPosition;
```

Agregamos los uniforms. En este caso no usaremos el uniform en el vertex shader. Podríamos omitirlo.

```C
uniform vec3 lightPos;
```

A continuación se encuentra el `main`. Todos los shader deben tener uno.
En este caso particular, entregaremos al fragment los valores de los attribute directamente como varying.

```C
void main(){
	myColor = color;
	myNormal = normal;
	myPosition = position;
	gl_Position = gl_ModelViewProjectionMatrix * vec4(myPosition,1.0);
}
```

El vértice que se dibujará finalmente en pantalla es la posición marcada con `gl_Position`. Aquí multiplicamos el vector posición con una matriz de 4x4 que aplica las transformaciones lineales (model-view) y la proyección. Estas matrices corresponden en nuestro programa principal a GL_MODELVIEW y GL_PROJECTION.

De trabajar con la última versión de OpenGL o WebGL debemos pasar estas matrices, generalmente como un uniform.

### Fragment Shader

Nuevamente incluimos la versión de OpenGL.

```C
#version 120
```

Agregamos los varyings que esta vez son la entrada a nuestro shader. Son los valores dados por el vertex e interpolados para cada fragment.

```C
varying vec4 myColor;
varying vec3 myNormal;
varying vec3 myPosition;
```

Agregamos los uniforms. Notar que `lightCol` no fue nombrada en el VS. Como el VS no la utiliza es descartada por este. En el FS si la usaremos y se conserva.

```C
uniform vec3 lightPos;
uniform vec3 lightCol;
```

El main del FS. Es acá en donde trabajamos la lógica del sombreado que buscamos conseguir.

```C
void main(){
	float d = max(dot(myNormal,normalize(lightPos-myPosition)),0.0);
	float blend = 0.5;
	vec3 color = blend*(lightCol*d) + (1-blend)*myColor.rgb;
	gl_FragColor = vec4(color,myColor.a);
}
```

El resultado buscado es que el objeto esté más iluminado por las caras que ven directamente la luz y aquellas que no la ven estén oscurecidas.

* Para conseguirlo calcularemos la dirección desde el fragmento a la luz: `normalize(lightPos-myPosition))`.
* Luego calcularemos el producto punto con la normal del fragmento: `dot(myNormal, ... )`
* Si este resultado es negativo, entonces la luz está por el otro lado de nuestra cara, por lo tanto el efecto de la luz debe ser mínimo: `max( ..., 0.0);`

El producto punto está directamente relacionado con el coseno. Usarlo nos dará un factor para determinar la inclinación relativa entre los vectores y así ponderar la contribución de la luz al color del objeto.

La salida del fragment es el color `gl_FragColor`. Es un vector de 4 componentes para Rojo, Verde, Azul y la transparencia o alfa.

### Nota para las versiones modernas de OpenGL

En las versiones más modernas de OpenGL los atributes y varying fueron renombrados por `in` y `out`. Además de incluir un cualificador `layout` que es usado para hacer el link con las aplicaciones.

Para reemplazar los atributos del Vertex Shader deberíamos escribir:

```C
layout(location = 0) in vec3 position;
layout(location = 1) in vec4 color;
layout(location = 2) in vec3 normal;
```

Usando los indices dados por `location` en nuestra aplicación.

## Compilando y usando Shaders

Ya tenemos construidos nuestros shaders. Pero necesitamos que nuestra aplicación los use. Para ello primero debemos compilar los shaders, generar el programa y dárselo a la ventana para que lo use.

Dejaremos la compilación y la asociación con la ventana en la fase de configuración, justo después de terminar la inicialización del MVC y OpenGL.

```Python
# Creamos el Shader y se lo entregamos a la vista
shader_program = Shader("basic_shader")
shader_program.compile()
v.useShader(shader_program)
```

Nuestro `shader_program` es un objeto que tendrá almacenados los códigos de los shaders y el programa en si. Los códigos los leeremos de los archivos y los guardaremos como un único string por shader. El programa es el resultado de la compilación de los shaders y es lo que se ejecuta en durante el pipeline de renderizado.

### Compilación

Los shaders son programas que corren en la tarjeta gráfica y deben ser compilados antes de ser usados. La compilación "traduce" de GLSL, un lenguaje comprensible por humanos a un lenguaje que entienda la tarjeta gráfica.

La creación del programa es una fórmula, a continuación los pasos a seguir.

* Se pide espacio a la CPU para crear un programa.
* Se crean los shaders. El fragment y vertex shader se crean a partir del código entregado.
  * Reservamos espacio para el shader.
  * Indicamos su código fuente.
  * Compilamos el shader.
  * Chequeamos errores.
* Establecemos una asociación entre el programa y el vertex y fragment shader.
* Chequeamos errores.
* Desasociamos el programa y los vertex y fragment shaders, luego los borramos.

> **Nota**: En el último paso estamos borrando los objetos en nuestra aplicación. Es buena práctica eliminarlos ahora que no son necesarios. El programa ya fue creado con éxito y está listo para ser usado por la tarjeta gráfica, borrarlos no lo afectará.

### Usando el shader

Nuestra vista tendrá una referencia directa al shader, de forma que pueda usarlo para renderizar.
Para que nuestra aplicación seleccione nuestro shader debe hacer un llamado a `glUseProgram`.

El último cambio que vimos en nuestra ventana fue cuando agregamos el color de fondo Es hora de mostrar algo interesante en pantalla. Comenzaremos dibujando un triángulo.

Primero dejaremos una referencia al modelo en la vista. Este valor lo agregaremos al final de la configuración.

```Python
class View:
    def __init__(self,(width,height),(fovy,near,far)):
        # ...
        self.model = None

# en main.py
v.model = m

run = True
while run:
    # ...
```

¿Qué cosas son relevantes en el modelo? En nuestro caso sólo dibujaremos una colección de vértices que se unen para formar un triángulo. Por los shaders que escribimos sabemos que al menos necesitamos una posición, una normal y un color para cada vértice. En el modelo guardaremos un arreglo intercalado con todo lo necesario para dibujar. Además necesitamos saber el tamaño de este arreglo y el tamaño de los vectores posición, color y normal.

```Python
class Model:
    def __init__(self,figure):
        self.array = None
        self.size = 0
        self.att_sz = (0,0,0)
        self.figure = figure
        self.has_changed = True
```

Además estableceremos un objeto `figure`. Es este objeto el que tiene los datos sobre posiciones, normales y colores para ser usados. Si trabajamos de esta forma, lo único que necesitamos para dibujar un nuevo modelo es cambiar la figura por una compatible.

```Python
def update(self):
    if self.has_changed:
        self.size = self.figure.size
        (psz,csz,nsz) = self.att_sz = self.figure.att_sz

        array = np.zeros(self.size, [
            ("position", np.float32, psz),
            ("color", np.float32, csz),
            ("normal", np.float32, nsz)])
        array["position"]= self.figure.position
        array["color"] = self.figure.color
        array["normal"] = self.figure.normal
        self.array = array
```

Cargaremos los datos en el arreglo sólo cuando el modelo cambie, por ejemplo si quisiésemos colocar animaciones. Inicialmente `has_changed` será `True` permitiendo actualizar el arreglo con el contenido de `figure`

En C esto podría ser una estructura. Como estamos en Python crearemos una clase que contenga lo necesario.

```Python
class Triangle:
    def __init__(self,...):
        self.position = # una lista de posiciones
        self.color = # una lista de colores
        self.normal = # una lista de normales
        self.size = # el tamaño de las listas
        self.att_sz = #tamaño del vector  (position,color,normal)
```

### Iniciando las ubicaciones (locations)

Debemos configurar nuestra vista para que pueda acceder a las variables de los shaders. Cada `uniform` y `attribute` tiene un índice o `location`. Debemos conocer este número en nuestra aplicación para enviarle datos al shader.

```Python
shader_program.uniform_location = {
    "lightPos": glGetUniformLocation(shader_program.program, "lightPos"),
    "lightCol": glGetUniformLocation(shader_program.program, "lightCol")
}
```

Guardaremos las `location` en un diccionario de python, así podremos trabajar con ellas usando el nombre de sus variables. Por ejemplo para usar `lightPos` escribimos `uniform_location["lightPos"]. La llamada a OpenGL `glGetUniformLocation` nos entrega el índice asociado al uniform.

Nosotros podemos asignarle los índices a los attributes con una llamada a `glBindAttribLocation`. Podríamos establecer que siempre que hablemos de `position` el `location` asociado sea 1 y así con todos los attributes. O podemos tener un diccionario como con los uniform.

```Python
shader_program.bindAttributeLocation({
    "position": 0,
    "color": 1,
    "normal": 2
})
```

Internamente el objeto Shader guarda una referencia al diccionario, y además hace el bind de los índices.

```Python
# En Shader.py
def bindAttributeLocation(self,locations):
    self.attribute_location = locations
    for loc_name in self.attribute_location:
        glBindAttribLocation(self.program, self.attribute_location[loc_name], loc_name)
```

Las ubicaciones han sido iniciadas, al fin podremos podemos dibujar el modelo.
Primero le daremos datos a los uniform.

```Python
# En View.py
self.shader_program.setUniform("lightCol",LIGHT_COLOR)
self.shader_program.setUniform("lightPos",LIGHT_POSITION)

# En Shader.py
def setUniform(self,name,value):
    glUniform3f(self.uniform_location[name], value[0], value[1], value[2])
```

Acá podemos ver como usamos el diccionario de ubicaciones para los uniform. `glUniform3f` asigna al uniform con la ubicación señalada los tres valores siguientes que deben ser `float` (indicado por 3f).

Estamos a punto de terminar la vista. Sólo necesitamos activar los attributes para dibujar el modelo.

```Python
self.shader_program.enableVAA("position")
self.shader_program.enableVAA("color")
self.shader_program.enableVAA("normal")

glDrawArrays(GL_TRIANGLES, 0, self.model.size)

self.shader_program.disableVAA("normal")
self.shader_program.disableVAA("color")
self.shader_program.disableVAA("position")
```

Estas funciones de `Shader.py` le entregan el location correspondiente a los métodos `glEnableVertexAttribArray` y `glDisableVertexAttribArray`. Estos métodos activan y desactivan los arreglos de datos asociados a los location, permitiendo la lectura por parte de los shader.

En medio se encuentra la llamada a `glDrawArrays` el cual dibuja usando triángulos, según especificado por GL_TRIANGLES. Este método dibujará partiendo desde el elemento 0 del arreglo de datos entregado y no terminará hasta dibujar `self.model.size` elementos. 

### Dibujando el modelo

Tenemos los datos del triángulo en `figure`. Como inicialmente `has_changed` es verdadero, sabemos por `Model.update` que modelo contiene los datos necesarios.

Pero OpenGL aún no recibe esos datos. Nos aseguraremos que Vista sepa que el modelo está listo para ser dibujado. Para esto usaremos `has_changed` al inicio de la sección de dibujo, antes de los uniform es un buen lugar.

```Python
if self.model.has_changed:
    self.shader_program.bindBuffer(self.buffer,self.model)
    self.model.has_changed = False
```

Recordar cambiar `has_changed` una vez que los datos fueron adquiridos por OpenGL.

Para cargar los datos necesitamos reservar un buffer de datos a la tarjeta gráfica. esto se consigue haciendo una llamada a `self.buffer = glGenBuffers(1)`. Guardaremos este buffer en `View`.

Nuestro Shader tiene información sobre los atributos y el modelo tiene los datos. Dejaremos que Shader realice la carga a OpenGL entregándole como argumento el buffer.

```Python
def bindBuffer(self,buffer,model):
    glBindBuffer(GL_ARRAY_BUFFER, buffer)
    glBufferData(GL_ARRAY_BUFFER, model.array, GL_STATIC_DRAW)
    (psz,csz,nsz) = model.att_sz
    
    stride = 4 * (psz+csz+nsz)
    offset = 0
    setAttribute(self.attribute_location["position"], psz, GL_FLOAT, False, stride, offset)
    offset = 4*psz
    setAttribute(self.attribute_location["color"], csz, GL_FLOAT, False, stride, offset)
    offset = 4*(psz+csz)
    setAttribute(self.attribute_location["normal"], nsz, GL_FLOAT, False, stride, offset)
```

Las primeras lineas del método señala que buffer será cargado con datos y la segunda indica la fuente de datos. Lo único que falta es entregarle a la tarjeta gráfica la información necesaria para distinguir entre position, color y normal.

El arreglo entregado tiene la siguiente estructura:

> [ position.x ,position.y, position.z, color.r, color.g, color.b, color.a, normal.x, normal.y, normal.z, position.x, ... ]

Para diferenciar entre atributos usamos `setAttribute`:
* `location` del atributo.
* Número de elementos en el vector. (`position` es de 3, `color` es de 4)
* Tipo del elemento. en nuestro caso todos son FLOAT.
* _normalized_ Si es verdadero el vector es normalizado.
* STRIDE en bytes.
* OFFSET en bytes.

OFFSET y STRIDE son los argumentos más importantes. Ambos trabajan con bytes y como son de tipo FLOAT multiplicaremos por 4 ya que los FLOAT se representan usando 4 bytes.

OFFSET es la distancia desde el inicio del arreglo al primer elemento de dicho atributo en número de bytes. La posición comienza en el índice 0, color en el 3 y normal en el 7. Esto coincide con los tamaños de los vectores anteriores:

* `position` no tiene vectores antes: 0*4
* `color` tiene a `position` un vector de tamaño 3: 3*4
* `normal` tiene a `position` y `color` de tamaños 3 y 4: (3+4)*4

STRIDE es la distancia en bytes entre dos elementos del mismo tipo. El primer elemento de position está a 40 bytes ([3+4+3]*4) del siguiente position. Esto es igual para todos los otros elementos.

`setAttribrute` hace un wrap (cubre) un método de OpenGL `glVertexAttribPointer`.
Antes de llamar al método debemos activar el atributo, y lo desactivamos luego de usarlo.
Además solicita que offset sea entregado como un puntero de C.

```Python
glEnableVertexAttribArray(loc)
glVertexAttribPointer(loc, _size, _type, normalized, stride, ctypes.c_void_p(offset))
glDisableVertexAttribArray(loc)
```

Ya tenemos todo lo necesario implementado, sólo falta agregar una figura de triángulo al modelo y ejecutar.

```Python
m = Model( Triangle((5,5,-15),(-5,-5,-15),(5,-5,-15)) )
```

![Configuramos tantas cosas y por fin tenemos un triángulo!](https://github.com/segonzal/CC3501-pythonGLSL/blob/master/wiki_img/trabajopracticoglsl02.png)

## Movimientos de cámara

Por fin vemos algo en la pantalla. Trataremos de que se mueva usando transformaciones lineales.

De estar trabajando con las últimas versiones de OpenGL debemos crear todas las operaciones de transformaciones lineales y multiplicarlas correctamente con MODELVIEW.

Por la versión de OpenGL que usamos podemos usar las transformaciones de OpenGL, las cuales aplicaremos antes de dibujar.

```Python
self.angle += 0.0001*dt*360

glTranslate(0,0,-20)
glRotate(-self.angle,1,0.5,1)
```

El `dt` es el tiempo entre ciclos de actualización. El controlador calcula el tiempo en mili segundos entre dos llamados a update y vista y modelo lo reciben como argumentos de sus métodos update.

Es interesante notar que ambas transformaciones tienen signo negativo. Realmente no movemos la cámara hacia atrás. Movemos todo el mundo hacia adelante y nosotros nos quedamos donde mismo.

## Dibujando un cubo

Tratemos de convertir nuestro triángulo en un cubo. Recibiremos como argumentos los dos vértices diagonalmente opuestos, como vimos en clases es lo único que necesitamos para definir el cubo.

```Python
class Cube:
    def __init__(self,a,b):
        self.position = [
            (a[0], a[1], a[2]),(a[0], a[1], b[2]),(a[0], b[1], b[2]),
            (a[0], b[1], b[2]),(a[0], b[1], a[2]),(a[0], a[1], a[2]),

            (b[0], a[1], a[2]),(b[0], b[1], b[2]),(b[0], a[1], b[2]),
            (b[0], b[1], b[2]),(b[0], a[1], a[2]),(b[0], b[1], a[2]),

            (b[0], a[1], a[2]),(b[0], a[1], b[2]),(a[0], a[1], b[2]),
            (a[0], a[1], b[2]),(a[0], a[1], a[2]),(b[0], a[1], a[2]),

            (b[0], b[1], a[2]),(a[0], b[1], b[2]),(b[0], b[1], b[2]),
            (a[0], b[1], b[2]),(b[0], b[1], a[2]),(a[0], b[1], a[2]),

            (a[0], a[1], a[2]),(a[0], b[1], a[2]),(b[0], b[1], a[2]),
            (b[0], b[1], a[2]),(b[0], a[1], a[2]),(a[0], a[1], a[2]),

            (a[0], a[1], b[2]),(b[0], b[1], b[2]),(a[0], b[1], b[2]),
            (b[0], b[1], b[2]),(a[0], a[1], b[2]),(b[0], a[1], b[2])]
        self.color = [(0,0,1,1)]*36
        self.normal = []
        self.normal.extend( [(+1.0,  0.0,  0.0)]*6 )
        self.normal.extend( [(-1.0,  0.0,  0.0)]*6 )
        self.normal.extend( [( 0.0, +1.0,  0.0)]*6 )
        self.normal.extend( [( 0.0, -1.0,  0.0)]*6 )
        self.normal.extend( [( 0.0,  0.0, +1.0)]*6 )
        self.normal.extend( [( 0.0,  0.0, -1.0)]*6 )
        self.size = 36
        self.att_sz = (3,4,3)
```

La estructura es inmediata. Establecemos un arreglo `position` con todos los vértices, un arreglo `color` con los colores y uno `normal` con las normales. Tenemos el cuidado de que elementos con el mismo índice coincidan con sus valores.

Además agregamos `size` con 36, representado los 36 vértices necesarios para definir el cubo
> 6 caras.
> 2 triángulos por cara.
> 3 vértices por triángulo.
> 6x2x3 = 36 vértices.

`att_sz` tiene el número de elementos para `position`, `color` y `normal` respectivamente.

Cambiamos la figura dada a nuestro modelo y tenemos nuestro cubo.

```Python
# m = Model(Triangle((5,5,-15),(-5,-5,-15),(5,-5,-15)))
m = Model(Cube((-5,-5,-5),(5,5,5)))
```

![Darnos todo ese trabajo con el triángulo nos permitió hacer el cubo mucho más sencillo.](https://github.com/segonzal/CC3501-pythonGLSL/blob/master/wiki_img/trabajopracticoglsl03.png)