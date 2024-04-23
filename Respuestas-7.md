# PUNTO 7

La diferencia fundamental entre memoria dinámica y estática es que la memoria estática se reserva durante la compilación y permanece constante durante toda la ejecución, mientras que la memoria dinámica se asigna y libera según sea necesario durante la ejecución del programa.

##Memoria Estática:

### Características:

Se reserva durante la compilación.
Permanece constante durante toda la ejecución del programa.
El tamaño y la ubicación se determinan antes de la ejecución.
Las variables estáticas se almacenan en una región de memoria especial llamada "segmento de datos estáticos".

### Casos de Uso:

Cuando necesitas conservar valores entre llamadas de función.
Para variables globales que deben mantener su valor durante toda la vida del programa.
Cuando el tamaño de los datos es conocido y constante.

## Memoria Dinámica:

### Características:

Se asigna y libera durante la ejecución del programa.
Permite que el programa solicite memoria según sea necesario y la libere cuando ya no se necesite.
La memoria dinámica se asigna en el "montículo" o "heap", una región de memoria más flexible que puede crecer o disminuir según las necesidades del programa.
Es responsabilidad del programador liberar la memoria asignada dinámicamente para evitar pérdidas de memoria (memory leaks) y otros problemas de gestión de memoria.

### Casos de Uso:

Cuando el tamaño de los datos es desconocido hasta el momento de la ejecución.
Para estructuras de datos que necesitan crecer o reducir su tamaño dinámicamente, como listas enlazadas, árboles binarios, etc.
Cuando la cantidad de memoria necesaria puede variar durante la ejecución del programa.
Para evitar el desperdicio de memoria cuando no se necesita reservar un espacio fijo para datos estáticos.
Cuando es necesario compartir datos entre diferentes partes del programa y las variables locales no son suficientes.