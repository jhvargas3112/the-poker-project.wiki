Repository rules

## Ramas

Se tienen dos ramas permanentes que son **Master** y **develop**. Los desarrolladores usarán otras ramas para trabajar en:

* **Nuevas tareas**: una tarea es algo interno del programa que no está relacionada directamente con la interacción del usuario con el programa. Por ejemplo, determinados cálculos.

* **Nuevas características**: una característica es algo que atañe directamente a la interacción del usuario con el programa, por ejemplo, una nueva funcionalidad o un nuevo end point de la API REST.

Por lo tanto los nombres de las ramas para nuevas tareas deben tener el formato **task/<nueva_tarea>**, mientras que las ramas para nuevas características deben tener el formato **feature/<nueva_característica>**. Por otro lado, las ramas para los test deben tener el formato **test/<nombre_test>** y las ramas para investigar, (spikes) **spike/<nombre_spike>**

Las nuevas ramas de trabajo se deben crear a partir de la rama **develop**. Es obligatorio tener la rama **develop** actualizada, por lo que se recomienda hacer **pull** cada vez que un desarrollador se ponga en marcha a trabajar.

## Commits

Se intentará que los commits tengán los mínimos cambios posibles, esto ayudará a una mejor comprensión del historial de cambios.

## Pull requests y merge

La dinámica de trabajo será será la siguiente:

Los cambios contenidos en las **ramas de trabajo** irán directamente a la rama **develop** y el contenido de esta irá finalmente a la rama **Master**.

Es obligatorio realizar **pull request** cada vez que se quiera hacer **merge** del contenido de los commit de alguna **rama de trabajo** con la rama **develop**. Los demás desarrolladores designados se encargarán de revisar el código de su compañero y aprobarán los cambios. Una vez aprobados los cambios, el autor de la **pull request** se encargará de hacer **merge** con la rama **develop**. Está manera de trabajar fomentará la revisión continua del código y, además, ayudará a que todos los miembros del equipo tengan nociones del trabajo realizado por los demás y al mismo tiempo conseguirán tener una visión global del estado proyecto. 