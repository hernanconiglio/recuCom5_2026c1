# Recuperatorio - Comision 5
## Programación con Objetos 1 UNAHUR - 2026C1

**APELLIDO, NOMBRE:**

**DNI:**

- [ ] Recupera primer parcial
- [ ] Recupera segundo parcial

## Criterio de evaluación

Se evaluará su solución prestando especial atención a:

- Pautas obligatorias (descritas abajo) correctamente cumplidas.
- Entendimiento y correcta aplicación de los conceptos vistos en la cursada: Objeto, mensaje, polimorfismo, colecciones, bloques, referencias, clases, herencia y tests unitarios.
- Correcto uso de recursos del lenguaje, como el atajo `property` y los métodos predefinidos disponibles para los distintos tipos de objetos.
- Prolijidad y legibilidad del código presentado.

## Pautas obligatorias para la entrega

Utilizaremos un sistema de 4 "checkpoints", a saber:

- **Checkpoint 1:** Push inicial. Clonar el repositorio remoto, modificar este archivo en la parte superior completando APELLIDO, NOMBRE y DNI con sus datos, marcar con x ( [x] ) qué parcial(es) recupera, y hacer un primer push.
- **Checkpoint 2:** Push a las 19hs.
- **Checkpoint 3:** Push a las 20hs.
- **Checkpoint 4:** Push final de entrega al terminar.

Este es el mínimo requerido, pero puede (y es recomendable) hacer más pushes para estar cubiert@ ante cualquier imprevisto. El último push es lo que se corrige.

## Estructura de archivos obligatoria

- Archivo `reservas.wlk`
- Archivo `especimenes.wlk`
- Archivo `inb.wlk`
- Archivo `inbTest.wtest`

## Nota importante

**Quienes deban recuperar solo el 1er parcial**, pueden modelar 1 solo objeto reserva y 1 solo objeto por cada tipo de espécimen (o sea objetos autodefinidos (wko)) pero igualmente respetando lo que se pide en el dominio (aunque haya que repetir atributos y métodos). O bien pueden optar por modelarlo con clases, en cuyo caso deben aplicar correctamente herencia, clase abstracta, etc.

**Quienes recuperen el 2do parcial (solo o junto al 1ro)** deben resolver el examen completo incluyendo la sección de especímenes complejos.

---

# Biodiversidad nacional y conservación de especies

## Introducción

Argentina concentra una de las biodiversidades de artrópodos más ricas del planeta. Insectos, arañas y miriápodos sostienen en silencio el equilibrio de sus ecosistemas: polinizan cultivos y flora nativa, controlan poblaciones de otras especies, y forman parte de cadenas tróficas que colapsarían sin ellos.

El **Instituto Nacional de Biodiversidad (INB)** lleva un registro de reservas naturales y los especímenes que las habitan. Se requiere modelar una parte de ese sistema: reservas, especímenes, especímenes complejos y el propio INB.

---

## Para tod@s

### Reservas

Cada reserva registra su *capacidad máxima de especímenes* (nunca menos de 2 ni más de 10) que puede albergar y su *nivel de urgencia*. El nivel de urgencia no cambia una vez establecido y por defecto es igual a un *nivel de urgencia promedio* que establece el **INB**, aunque puede asignarse un valor distinto al crearse una nueva.

También lleva registro de los *especímenes* que tiene, y puede *incorporar un espécimen* siempre que haya lugar (que no se haya alcanzado la capacidad máxima). Si se intenta incorporar uno cuando ya se alcanzó dicha capacidad, debe producirse un error con el mensaje "Capacidad máxima de la reserva alcanzada, no puede incorporarse un nuevo espécimen.". Asimismo debe poder *remover un espécimen* de entre los registrados.

Además toda reserva sabe:

* La *cantidad de especímenes especialistas* que alberga.
* Su *capacidad operativa total*: la suma de la capacidad de contribución de todos sus especímenes.
* Si *está activa*: cuando posee al menos un espécimen especialista y su capacidad operativa total supera un valor *mínimo operativo* definido por el **INB**.
* Si *es urgente*: sucede cuando su nivel de urgencia es mayor o igual al 120% del nivel de urgencia promedio (indicado por el INB).

También debe poder *entrar en acción*, lo que hará que todos sus especímenes *ejerzan su función* ecológica.

### Especímenes

Cada espécimen registra su *vitalidad* (inicia en 1), la *función* ecológica que ejerce (por defecto **polinización**) y la *reserva a la que pertenece*.

Un espécimen puede *cambiar de función* ecológica en cualquier momento, dada otra función específica.

De cualquier espécimen interesa conocer su *capacidad de contribución* al equilibrio de la reserva, si *es especialista* (lo cual depende de cada especie), y que pueda *ejercer su función*. La capacidad de contribución base de cualquier espécimen se calcula multiplicando su vitalidad por un valor que depende de la urgencia de la reserva en la cual habita: si la misma es urgente es 5, si no 3.

Cada vez que un espécimen ejerce su función sucede lo siguiente:

- Su vitalidad varía cierto porcentaje según su función actual (existen solo tres por ahora): si es **polinización** aumenta 20%, si es **depredación** disminuye 10% y si es **camuflaje** aumenta 10%. Tener en cuenta que la vitalidad nunca puede superar 8 ni bajar de 1.

`Ayudín (pensar antes de escribir código):`

>Friendly reminder matemático: 100 x 1 = 100; 100 x 1.15 = 115; 100 x 0.80 = 80.

- Luego provoca que la reserva a la que pertenece *cambie su capacidad máxima* según valores específicos que dependen también de la función actual. Si es **polinización** aumenta en 2, si es **depredación** disminuye 1 y si es **camuflaje** no aumenta ni disminuye. Tener en cuenta los límites mínimo y máximo de la capacidad máxima de cualquier reserva.

`Ayudín (pensar antes de escribir código):`

>¿A quién le corresponde tener la "habilidad" de cambiar la capacidad máxima de la reserva? ¿Cómo "ordeno" que un objeto cambie su estado interno desde otro objeto?

>Hay quienes dicen que la "resta" no existe, solo las sumas. Y Wollok permite usar números negativos.

Para este sistema reducido se deben modelar dos *tipos de especímenes*: bicho palo y araña tigre. Ambos se describen a continuación.

#### Bicho palo (Phasmatodea)

![alt text](./assets/bicho_palo.jpg)

Este espécimen tiene un valor que indica su *visibilidad*, que por defecto es 10. No puede variar dicho valor pero sí puede asignarse otro al crear un nuevo Bicho palo. 

Su capacidad de contribución se calcula dividiendo la contribución común de cualquier espécimen por su visibilidad.

Solo se lo considera especialista si su visibilidad es de al menos 15.

#### Araña tigre (Argiope argentata)

![alt text](./assets/argiope.jpg)

Como toda araña, la Araña tigre caza para comer y sobrevivir. Debe entonces poder *cazar una presa* específica dada (siempre se trata de algún otro espécimen), lo que provoca que tanto cazador como cazado cambien su función. La araña pasa a tener función **depredación**, mientras que la presa, en un intento inútil de sobrevivir, cambia a **camuflaje**.

Estas arañas son consideradas siempre especialistas, y al ejercer su función, luego de hacer lo que cualquier otro espécimen, cazan al *espécimen con menor contribución* de la reserva a la que pertenece.

`Ayudín (pensar antes de escribir código):`

>¿Quién lleva registro de los especímenes de la reserva? ¿A quién le corresponde saber responder cuál es el espécimen con menor contribución que tiene?

---

## Solo para quienes recuperen el 2do parcial

### Especímenes complejos

Los especímenes complejos no dejan de ser especímenes, pero además de tener las características comunes a todos los demás, tienen otras que son particulares y los distinguen:

* Cada espécimen complejo sabe responder cuál es su *particularidad*.
* Pueden *variar el valor de esa particularidad* con un factor de multiplicación (valor numérico) dado.
* Se consideran especialistas solo si dicha particularidad es de al menos 50.
* Al cambiar de función ecológica, primero varían el valor de su particularidad dependiendo de la nueva función dada, con el mismo criterio que usan los especímenes comunes para variar su vitalidad (si es **polinización** aumenta 20%, si es **depredación** disminuye 10% y si es **camuflaje** aumenta 10%). Luego cambian su función actual normalmente como cualquier espécimen.

Se requiere modelar los siguientes dos subtipos de especímenes complejos:

#### Mariposa Morpho (Morpho menelaus)

![alt text](./assets/morpho.jpg)

La *particularidad* de estas mariposas de alas brillantes es su *intensidad de reflexión*, un valor fijo que debe asignarse al crearla.

Para ser especialista, debe cumplir con lo mismo que cualquier espécimen complejo y además su función ecológica no debe *ser compleja*. Tener en cuenta que la única función entre las tres posibles que se considera compleja es **camuflaje**.

`Ayudín (pensar antes de escribir código):`

>Similar a lo anterior: ¿A quién le corresponde saber responder si la función es compleja o no? Recordá lo que decía el abuelo: "Esto antes era todo un campo de polimorfismo".

Si este tipo de mariposa intenta variar su particularidad no sucede nada ya que en este caso se trata de un valor fijo.

#### Escarabajo bombardero (Brachinus)

![alt text](./assets/escarabajo.png)

El método de defensa de este tipo de escarabajo (se podría decir que "tira bombas de ácido") necesita de una *reserva química* que lleva en su abdomen y puede ir aumentando o disminuyendo con el tiempo. Esta es su *particularidad* e inicia en 100.

Tiene además una "restricción vital": Si bien cambia de función de la misma forma que cualquier espécimen, antes de hacerlo comprueba si es especialista. Si no lo es, se produce un error con el mensaje "Un escarabajo no especialista no puede cambiar de función.".

Por otro lado, varía su particularidad simplemente multiplicando su reserva química por el factor dado.

---

## Para tod@s

### El Instituto Nacional de Biodiversidad (INB)

El INB lleva registro de ciertas *reservas* que administra y define un *mínimo operativo* que por defecto es 70, pero puede ser modificado asignándole un nuevo valor específico.

El INB debe poder:

* Indicar el *nivel de urgencia promedio*, que depende de si tiene al menos una reserva:
  * Si tiene reserva(s), es el promedio calculado a partir del nivel de urgencia de las mismas.
  * Si no tiene ninguna, es igual a 15.
* Devolver una lista con los *especímenes con menor contribución* a partir del espécimen de menor contribución de cada reserva registrada.
* Indicar cuales son las *reservas urgentes* entre las administradas.
* Indicar cuál es la *primera reserva urgente*.
* Indicar si *hay alguna reserva con mayor capacidad* operativa total que un valor dado.
* Saber cuál es la *reserva con mayor capacidad operativa total* del instituto.
* Saber si *todas las reservas están activas*.

Asimismo, el INB puede:

* *Registrar una nueva reserva*, lo que la agrega al registro de reservas.
* *Crear una nueva reserva* con nivel de urgencia 30 y capacidad máxima 5. La colección de especímenes de esta nueva reserva se establece a partir de los especímenes de menor contribución del instituto, que hace que todos ellos *cambien su reserva* a la nueva recién creada. Recién luego de esto, el instituto agrega la reserva recién creada a su registro. Cuando un espécimen cambia de reserva a una nueva dada:
  * Hace que la nueva reserva lo incorpore a su registro de especímenes.
  * Hace que la reserva actual lo remueva de su registro de especímenes.
  * Su reserva a la que pertenece pasa a ser la nueva dada. 

`Ayudín (pensar antes de escribir código):`

>Para este último requerimiento tener en cuenta las referencias locales, es decir, que pueden crearse y "vivir" solo dentro del método que se está definiendo.

>Para lograr el "cambio de reserva" de los especímenes, preguntarse nuevamente quién es responsable de hacerlo y considerar: ¿Se podrá evitar el acceso y modificación del estado del espécimen desde afuera del objeto?

### Tests mínimos a realizar

Considerando el siguiente escenario inicial:

* Una primera reserva con urgencia 20 y capacidad máxima 5 y una segunda con urgencia 10 y capacidad máxima 3.

* Un bicho palo y una araña tigre que pertenecen ambos a la primera reserva.

* Una mariposa morpho con intensidad de reflexión de 60 y Un escarabajo bombardero que pertenecen ambos a la segunda reserva.

* El INB administrando las reservas mencionadas.

Comprobar que:

* La mariposa morpho es especialista.

* Si la mariposa morpho cambia su función a camuflaje deja de ser especialista.

* Si al escarabajo bombardero se le cambia la función a depredación, su reserva química (su particularidad) disminuye a 90.

* Si el escarabajo bombardero varía su particularidad con factor 0.4, al intentar cambiar de función arroja el error correspondiente.

* El espécimen de menor contribución de la primera reserva es el bicho palo.

* Si la araña tigre y luego el bicho palo ejercen su función (en ese orden), la capacidad de contribución de este último entonces es exactamente 0.55.

* La primera reserva urgente del INB es la primera reserva mencionada en el escenario inicial.

* Si la mariposa morpho ejerce su función, entonces ahora la lista de especimenes de menor contribución del INB es una que contiene al bicho palo y el escarabajo bombardero.

## Por punto extra (opcional)

### Para quien recupera primer parcial

- Seleccionar un objeto bien conocido (wko) de los que haya modelado en su solución y fijándose en el mismo:

  - Seleccione un atributo (si tiene) y explique brevemente y con sus palabras por qué lo modeló así (¿Por qué es atributo y no método? ¿Por qué constante/variable? ¿Por qué tiene (o no) getter/setter?)

  - Seleccione un método y explique brevemente y con sus palabras por qué lo modeló así (¿Por qué es método y no atributo? ¿Por qué es de indicación/consulta? ¿Por qué resuelve lo pedido en la consigna?)

### Para quien recupera segundo parcial

- Seleccionar una clase de las que haya modelado en su solución que herede de otra, y fijándose en la misma:

  - Explique brevemente y con sus palabras por qué lo modeló así (¿Por qué hereda? ¿Por qué hereda de esa superclase en particular y no otra?)

  - Seleccione un método que sobrescriba al heredado y explique brevemente y con sus palabras por qué lo modeló así (¿Por qué es necesario que sobrescriba? ¿Por qué usa (o no) super()?)

>Nota:

>Las preguntas son a modo de ejemplo/guía para facilitar sus explicaciones.

>Dichas explicaciones deben ser breves (al grano, no más de 3 o 4 líneas), con sus palabras y con enfoque conceptual.

>Se considera un punto extra para cada recuperatorio. En caso de estar recuperando ambos parciales y contestar satisfactoriamente las dos partes, tendrá un punto extra en cada uno.

---

## Para leer después de terminar (opcional, datos para nerds curios@s)

### Bicho palo:

>No es una rama. Es un insecto que se hace pasar por una, con un detalle que asombra a quien lo descubre: el movimiento. El bicho palo balancea su cuerpo de manera rítmica, imitando el vaivén de una ramita mecida por el viento. A lo largo de su vida muda su exoesqueleto varias veces, volviéndose más eficaz con cada ciclo. Algunas especies se reproducen sin necesidad de macho —un proceso llamado partenogénesis— y son capaces de regenerar extremidades perdidas.

### Araña tigre:

>Una de las más hermosas de Argentina. Sus bandas amarillas y negras, el abdomen plateado y su tela geométrica con una característica franja en zigzag la hacen inconfundible. Completamente inofensiva para los humanos, es sin embargo una depredadora extraordinariamente eficiente: una sola puede capturar cientos de insectos perjudiciales por temporada. Su presencia en un jardín o campo es indicador de equilibrio ecológico.

### Mariposa morpho:

>El azul de sus alas no es un pigmento: es una ilusión óptica generada por miles de nanoestructuras microscópicas en cada escama, que refractan la luz y producen ese color iridiscente que cambia según el ángulo de visión. Nanotecnología natural que la industria científica intenta replicar sin lograrlo del todo. En Argentina y en toda América del Sur, la deforestación y el tráfico ilegal la han llevado a una situación de vulnerabilidad creciente. Es polinizadora de largo alcance: conecta parches de vegetación distantes entre sí que de otro modo quedarían aislados.

### Escarabajo bombardero:

>Cuando se siente amenazado, este escarabajo mezcla dos compuestos químicos almacenados por separado en su abdomen y los expulsa a más de 100°C con un pop audible, apuntando con precisión hacia el atacante. El mecanismo es tan refinado que puede disparar en pulsos controlados. Existe en Argentina y en casi todo el mundo, aunque pocos saben que lo tienen en el jardín.
