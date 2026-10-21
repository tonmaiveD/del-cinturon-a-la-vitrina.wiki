Los bólidos se actualizan solos una vez al día, hacia las 7:30 de la mañana en hora UTC, aunque GitHub a veces retrasa estas tareas varias horas. Los datos no son en tiempo real. La web muestra tres fechas por separado, la de la última consulta al CNEOS, la del último cambio en sus datos y la del evento más reciente, porque una consulta sin novedades también cuenta como señal de que todo funciona.

Cada día una tarea de GitHub Actions descarga la base completa de la API Fireball y la compara con la que ya estaba guardada. Si no hay cambios, guarda solo la fecha de la consulta y la publica. Si los hay, calcula las órbitas solo de los eventos nuevos o revisados, regenera el informe, valida los datos, pasa todas las pruebas y la auditoría, y únicamente entonces guarda los datos en el repositorio y publica la web.

Si algo falla en cualquiera de esos pasos, no se guarda ni se publica nada, y la web sigue mostrando la última versión buena. Lo mismo ocurre si el CNEOS revisa algún evento de referencia o cambia el formato de su respuesta. GitHub avisa por correo de cada ejecución fallida.

Las órbitas ya calculadas no se repiten. Cada una lleva una huella de los datos y del método con que se obtuvo, y solo se recalcula cuando cambia alguno de los dos.

Otra tarea diaria, doce horas después, revisa la web publicada. Falla, y GitHub avisa por correo, si la web no responde, si los datos no se pueden leer o si la última consulta al CNEOS tiene más de cuarenta y ocho horas. GitHub desactiva las tareas programadas de los repositorios que pasan sesenta días sin actividad, pero como cada consulta deja un commit eso no debería ocurrir. Si pasara, se reactiva desde la pestaña Actions del repositorio.
