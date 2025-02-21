# Requerimientos Funcionales. 

**1.1 Gestión de usuarios**
* RF01: El sistema debe permitir el registro e inicio de sesión de estudiantes y docentes.
* RF02: El docente debe poder gestionar grupos (crear, editar, eliminar) y visualizar resultados de los estudiantes.
* RF03: Los estudiantes deben poder actualizar su perfil (nombre, foto de perfil, etc.).

**1.2 Gamificación**
* RF04: Los estudiantes deben poder ganar experiencia (XP) al completar retos.
* RF05: El sistema debe tener diferentes niveles que los estudiantes pueden alcanzar al acumular XP.
* RF06: Cada reto debe tener un grado de dificultad (fácil, medio, difícil).
* RF07: Los estudiantes deben ganar puntos al completar retos.
* RF08: El sistema debe asignar insignias a los estudiantes según su progreso y logros.
* RF09: Debe haber un ranking individual basado en puntos y niveles.

**1.3 Gestión de retos**
* RF10: Cada reto debe tener una descripción, nivel de dificultad, puntos otorgados y XP.
* RF11: Los estudiantes deben poder visualizar los retos disponibles.
* RF12: Los retos deben admitir tres tipos de respuestas:
Selección múltiple (una o varias opciones correctas).
Verdadero o falso.
Escritura de un número como respuesta.
* RF13: Los estudiantes deben poder enviar sus respuestas a los retos.
* RF14: El sistema debe validar automáticamente las respuestas de los retos según el tipo de pregunta.

**1.4 Seguimiento y estadísticas**
* RF15: El estudiante debe poder visualizar su progreso (XP, puntos, insignias, nivel).
* RF16: El docente debe poder ver estadísticas generales de los estudiantes.

**1.5 Notificaciones y feedback**
* RF17: El sistema debe enviar notificaciones a los estudiantes cuando suban de nivel o ganen una insignia (Pop Up).
* RF18: Los estudiantes deben recibir retroalimentación sobre sus respuestas en los retos.


# Requerimientos No Funcionales.

**2.1 Usabilidad**
* *RNF-01: La interfaz debe ser intuitiva y fácil de navegar tanto para estudiantes como docentes.
* *RNF-02: La aplicación debe proporcionar una experiencia atractiva con elementos visuales de gamificación.

**2.2. Rendimiento**
* *RNF-03: La respuesta del sistema a cualquier acción del usuario no debe superar los 5 segundos.
* *RNF-04: El sistema debe soportar múltiples usuarios concurrentes sin degradación del rendimiento.

**2.3. Seguridad**
* *RNF-05: Los datos de los usuarios deben almacenarse de manera segura.
* *RNF-06: Solo los administradores deben poder modificar o eliminar usuarios.
* *RNF-07: Se debe implementar autenticación segura (ejemplo: JWT o OAuth).

**2.4. Disponibilidad**
* *RNF-08: El sistema debe estar disponible al menos el 99% del tiempo.

**2.5. Compatibilidad y Accesibilidad**
* *RNF-10: La app debe ser compatible con navegadores modernos (Chrome, Firefox, Edge).



ELIMINADO: 
* *RNF-08: La aplicación debe ser escalable para admitir un número creciente de estudiantes.`


