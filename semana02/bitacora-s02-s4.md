# Bitácora de trabajo – Semana 02, Sesión 04

## 1. Datos de identificación

- **Estudiante:** Celinda Luque
- **Usuario de GitHub:** celitaluque
- **Entorno de trabajo:** WSL2 – Ubuntu
- **Directorio de trabajo:** `/home/vikinuk/ucps-s02`
- **Tema:** Búsqueda de información en archivos, filtros, redirecciones y generación de reportes.
- **https://github.com/celitaluque/estructura-ti/new/main/semana02

## 2. Archivos utilizados

Se trabajó con el archivo `registros/servicios.log`, que contiene ocho registros de actividad de los equipos y servicios. Su contenido es:

```text
08:00 INFO caja01 inicio
08:05 ERROR caja01 sin_conexion
08:06 INFO caja02 inicio
08:10 WARN servidor espacio_bajo
08:12 ERROR caja02 inventario_no_disponible
08:15 INFO servidor respaldo_ok
08:18 error caja01 reintento_fallido
08:20 INFO router enlace_ok
```

## 3. Desarrollo de ejercicios

### 3.1. Búsqueda de registros de error

Comandos utilizados:

```bash
grep "ERROR" registros/servicios.log
grep -n "ERROR" registros/servicios.log
grep -ni "ERROR" registros/servicios.log
```

La búsqueda exacta `grep "ERROR"` devuelve las coincidencias que contienen ERROR en mayúsculas:

```text
08:05 ERROR caja01 sin_conexion
08:12 ERROR caja02 inventario_no_disponible
```

Al utilizar `-n`, se muestran los números de línea:

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
```

Con `-ni`, la búsqueda no distingue entre mayúsculas y minúsculas e incluye también la línea que contiene `error` en minúsculas:

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
```

`grep` busca texto dentro del contenido de los archivos; `-n` muestra el número de línea y `-i` ignora la diferencia entre mayúsculas y minúsculas.

### 3.2. Localización de archivos

```bash
find registros -type f -name "*.log"
```

Resultado:

```text
registros/servicios.log
```

El comando `find` localiza archivos y directorios a partir de una ruta y criterios de búsqueda. En este caso, busca archivos regulares (`-type f`) cuyo nombre termina en `.log`.

### 3.3. Guardar las coincidencias en un reporte

```bash
grep -ni "ERROR" registros/servicios.log > reportes/errores.txt
cat reportes/errores.txt
```

Contenido generado en `reportes/errores.txt`:

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
```

El operador `>` redirige la salida del comando a un archivo. Si el archivo no existe, lo crea; si existe, reemplaza su contenido.

### 3.4. Añadir una nota al reporte

```bash
printf "Revision de practica completada\n" >> reportes/errores.txt
cat reportes/errores.txt
```

Contenido final esperado de `reportes/errores.txt`:

```text
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
Revision de practica completada
```

El operador `>>` agrega información al final del archivo sin borrar las líneas que ya contiene. `printf` imprime el texto indicado y `\n` introduce el salto de línea.

### 3.5. Uso de tuberías y generación del reporte de caja01

```bash
grep -i "ERROR" registros/servicios.log | grep "caja01"
grep -i "ERROR" registros/servicios.log | grep "caja01" > reportes/caja01.txt
cat reportes/caja01.txt
```

Resultado de la búsqueda filtrada:

```text
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido
```

Contenido de `reportes/caja01.txt`:

```text
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido
```

La tubería `|` envía la salida del primer comando como entrada del segundo. El primer `grep -i` encuentra los registros con ERROR o error, y el segundo `grep` conserva únicamente las líneas que contienen `caja01`. Finalmente, `>` guarda el resultado en `reportes/caja01.txt`.

## 4. Respuestas y análisis

- **¿Cuál es la diferencia entre `grep` y `find`?** `grep` busca coincidencias de texto dentro del contenido de los archivos; `find` localiza archivos o directorios según su ubicación y criterios, como el nombre o el tipo.
- **¿Qué diferencia existe entre `>`, `>>` y `|`?** `>` crea o reemplaza el contenido de un archivo; `>>` agrega contenido al final; `|` conecta dos comandos y pasa la salida del primero al segundo.
- **¿Qué evidencia muestra el caso de caja01?** En el registro aparecen dos eventos asociados a caja01: uno con el mensaje `sin_conexion` y otro con `reintento_fallido`.
- **¿Estos registros permiten determinar la causa raíz del problema?** No. Los registros permiten identificar eventos y mensajes asociados a caja01, pero por sí solos no demuestran la causa raíz de una falla. Se necesitaría revisar más información técnica y contexto.

## 5. Conclusión

La sesión permitió practicar búsquedas de texto con `grep`, localización de archivos con `find`, uso de números de línea y búsquedas sin distinción entre mayúsculas y minúsculas. También se aplicaron redirecciones y tuberías para guardar y filtrar resultados, generando reportes de errores generales y de caja01. Se comprendió que los registros ayudan a identificar incidencias, aunque no siempre son suficientes para establecer sus causas.

**Evidencias previstas para el repositorio:** `bitacora-s02-s03.md`, `bitacora-s02-s04.md` y `caja01.txt`, dentro de la carpeta de Semana 02 del repositorio `estructura-ti`. La publicación se realiza mediante **Add file → Upload files** en GitHub.
