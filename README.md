# anauj

Herramienta CASE escrita en Racket que genera aplicaciones web prototipo a partir del esquema de una base de datos PostgreSQL.

| Dato | Detalle |
|---|---|
| Trabajo de grado | ANAUJ, herramienta CASE generadora de código fuente de aplicaciones web prototipo |
| Autor | Héctor Mauricio Cabrera Murillo Mejía |
| Director | Carlos Andrés Delgado Saavedra |
| Codirector | Víctor Andrés Bucheli Guerrero |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2016 |
| Repositorios del trabajo | [C01-anauj](https://github.com/cardel-trabajos-de-grado/C01-anauj): código de la herramienta |
| Repositorio original | [hmcab/anauj](https://github.com/hmcab/anauj) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C01-anauj-web/ |

## De qué trata

Escribir el código de una aplicación toma tiempo y deja espacio para errores. El trabajo busca reducir ese esfuerzo con una herramienta CASE que genera el código de una aplicación web prototipo a partir de un esquema relacional, y con ella examina si la programación funcional en Racket sirve para construir generadores de este tipo.

anauj toma un esquema de base de datos y genera la interfaz gráfica y las funciones CRUD de una aplicación web. El usuario configura la generación desde el navegador: escoge el esquema, las tablas, los campos y las consultas. El resultado es código Racket que se ejecuta aparte, en su propio servidor.

## Cómo funciona

1. `recoleccion-datos/codegen.rkt` levanta un servidor web en el puerto 8000 con páginas de ingreso, registro, configuración y vista.
2. En la página de configuración se definen los campos visibles de cada tabla y las instrucciones `SELECT`, `INSERT`, `UPDATE` y `DELETE` que tendrá el prototipo. Cada instrucción admite condiciones compuestas con `and` y `or`.
3. Los módulos de `generacion-datos/`, apoyados en macros de Racket, leen esa configuración y escriben la aplicación en `generacion-datos/apps/<esquema>/`.
4. La herramienta inicia o detiene la aplicación generada con un comando del sistema.

El repositorio incluye una aplicación ya generada, `apps/empven`, que gestiona ventas de empleados y escucha en el puerto 8900. También trae tres esquemas de ejemplo:

| Esquema | Tablas |
|---|---|
| `empven` | departamento, ciudad, empleado y ventas |
| `estmat` | estudiante, docente, materia y matrícula |
| `pedrest` | cliente, categoría, menú, pedido y detalle |

La base `codegen` guarda los usuarios, los esquemas, los proyectos y una tabla `estado` que impide dos usos simultáneos de la herramienta.

## Tecnologías

- Racket, con `web-server/servlet`, `web-server/dispatch` y la biblioteca `db`
- Paquete `planet neil/html-writing:2:0`
- PostgreSQL
- JavaScript, jQuery y Bootstrap en las páginas

El repositorio no declara las versiones de Racket ni de PostgreSQL.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `almacenamiento-datos/conn.rkt` | Conexión y consultas a PostgreSQL |
| `generacion-datos/` | Generador: campos, tablas, CRUD y vistas |
| `generacion-datos/conf.rkt` | Constantes con las rutas de la instalación |
| `generacion-datos/data/` | Configuración guardada de cada esquema |
| `generacion-datos/apps/` | Aplicaciones generadas |
| `recoleccion-datos/codegen.rkt` | Servidor e interfaz de la herramienta |
| `recoleccion-datos/htdocs/` | JavaScript, estilos y esquemas SQL |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar. Los cinco primeros siguen las instrucciones del autor.

1. Instalar Racket y PostgreSQL. El servidor de base de datos debe atender en `localhost:5432`.
2. Crear la base `codegen` y cargar `recoleccion-datos/htdocs/schemas/codegen.sql`.
3. Cargar `empven.sql` y `estmat.sql`, de la misma carpeta.
4. Ajustar el usuario y la contraseña de PostgreSQL en `almacenamiento-datos/conn.rkt`.
5. Cambiar las rutas de `generacion-datos/conf.rkt` por la carpeta donde quedó el proyecto.
6. Iniciar la herramienta y abrir `http://localhost:8000/codegen`:

```bash
racket -t recoleccion-datos/codegen.rkt
```

Si aparece el mensaje "Aplicación en uso", se libera la herramienta con esta consulta en la base `codegen`:

```sql
update estado set estado='false' where id='anauj';
```

## Resultados

El documento del trabajo (capítulo 6) reporta pruebas de aceptación, una comparación con Code on Time y ASPRunner.NET, y una encuesta de usabilidad. La encuesta se hizo entre diciembre de 2015 y febrero de 2016 con 21 docentes, egresados y estudiantes de sistemas, que siguieron unos videos y generaron un prototipo.

| Aspecto | Resultado |
|---|---|
| El proceso es útil para generar un prototipo | 21 de 21 |
| El proceso es rápido o muy rápido | 14 de 21 |
| Facilidad de manejo | 3,09 de 5 |
| Edición de los campos | 3,61 de 5 |
| Edición de las funciones CRUD | 3,85 de 5 |
| Diseño de la interfaz | 2,90 de 5 |
| Satisfacción general | 75,23 % |

En la comparación, las tres herramientas coinciden en la configuración guiada y en el código dividido en módulos. A anauj le faltan la generación automática de las operaciones básicas, la consulta a la base de datos como fuente de los campos y el código indentado. El autor advierte que esa valoración depende de su percepción y no es concluyente.

## Limitaciones

- El documento presenta la herramienta como un prototipo: la separación de datos por usuario quedó limitada y el código generado sale sin indentar.
- Las rutas de `conf.rkt` son absolutas y hay que cambiarlas en cada equipo.
- Los campos de fecha se reconocen por una lista fija de nombres: `fecnac`, `fecventa` y `fecped`.
- La herramienta inicia y detiene las aplicaciones con `pgrep` y `kill`, propios de sistemas tipo Unix. El documento, en cambio, menciona también Windows.
- No hay pruebas automáticas.

## Licencia

El repositorio no declara licencia.
