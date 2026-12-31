# Bitácora de trabajo – Semana 02, Sesión 03

## 1. Datos de identificación

- **Estudiante:** Celinda Luque
- **Usuario de GitHub:** celitaluque
- **Entorno de trabajo:** WSL2 – Ubuntu
- **Directorio de trabajo:** `/home/vikinuk/ucps-s02`
- **Tema:** Lectura, copia, renombrado, movimiento y eliminación controlada de archivos.
- **https://github.com/celitaluque/estructura-ti/new/main/semana02

## 2. Preparación del entorno

Se organizó el directorio de práctica `ucps-s02` con las carpetas `docs`, `archivo`, `registros` y `reportes`. Se crearon los archivos de texto de trabajo y se revisó su contenido.

Contenido de `docs/inventario.txt`:

```text
servidor archivos e inventario
router comunicacion
cajas venta y consulta
```

Contenido de `registros/servicios.log`:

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

### 3.1. Lectura de archivos

Se utilizaron los comandos:

```bash
cat docs/inventario.txt
less registros/servicios.log
```

`cat` permitió visualizar el contenido completo de `inventario.txt`. Con `less` se recorrió el registro de servicios; dentro del visor se utilizó `/ERROR` para buscar el término, `n` para avanzar a la siguiente coincidencia y `q` para salir.

### 3.2. Navegación entre directorios

```bash
cd docs
pwd
cd ..
pwd
```

Resultados de la ruta de trabajo:

```text
/home/vikinuk/ucps-s02/docs
/home/vikinuk/ucps-s02
```

El comando `cd docs` ingresó a la carpeta `docs`; `cd ..` permitió regresar al directorio principal de la práctica. `pwd` mostró la ruta actual en cada caso.

### 3.3. Copia, renombrado y movimiento

Se ejecutaron los siguientes comandos:

```bash
cp -i docs/inventario.txt docs/revision.txt
ls docs
mv -i docs/revision.txt docs/informe.txt
ls docs
mv -i docs/informe.txt archivo/informe.txt
ls docs
ls archivo
```

Resultados esperados de las verificaciones:

- Después de copiar: `docs` contiene `inventario.txt` y `revision.txt`.
- Después de renombrar: `docs` contiene `inventario.txt` e `informe.txt`.
- Después de mover: `docs` conserva `inventario.txt` y `archivo` contiene `informe.txt`.

La opción `-i` solicita confirmación antes de sobrescribir un archivo existente. `cp` crea una copia y conserva el archivo original; `mv` cambia el nombre o la ubicación del archivo original.

### 3.4. Eliminación controlada de una copia

```bash
cp -i archivo/informe.txt docs/borrador.txt
ls docs
rm -i docs/borrador.txt
ls docs
ls archivo
```

Se creó `borrador.txt` como copia de práctica y se indicó su eliminación con `rm -i`. La eliminación se limita a ese archivo desechable. Antes de confirmar, se debe comprobar que la ruta indicada sea exactamente `docs/borrador.txt`.

Después de la eliminación, el contenido esperado de las carpetas es:

```text
docs:
inventario.txt

archivo:
informe.txt
```

**Precaución:** `rm` elimina el archivo y normalmente no lo envía a la papelera. Por ello, se debe revisar cuidadosamente el nombre y la ruta antes de confirmar. No se deben utilizar comodines ni opciones de eliminación recursiva en este ejercicio.

### 3.5. Reto individual

Se propuso copiar el inventario, cambiar el nombre de la copia y trasladarla a la carpeta `archivo`:

```bash
cp -i docs/inventario.txt docs/nota.txt
mv -i docs/nota.txt docs/nota-revisada.txt
mv -i docs/nota-revisada.txt archivo/nota-revisada.txt
ls docs
ls archivo
```

Al finalizar, la organización esperada es:

```text
docs:
inventario.txt

archivo:
informe.txt
nota-revisada.txt
```

El archivo original `docs/inventario.txt` permanece en su ubicación. La copia cambia de nombre a `nota-revisada.txt` y se traslada a `archivo`.

## 4. Aprendizajes y respuestas

- **¿Cuál es la diferencia entre `cp` y `mv`?** `cp` crea una copia y mantiene el archivo original; `mv` mueve o renombra el archivo original.
- **¿Cómo se sale de `less`?** Presionando la tecla `q`.
- **¿Qué precaución se debe tener con `rm`?** Verificar cuidadosamente la ruta y el nombre del archivo, porque la eliminación puede ser definitiva.
- **¿Para qué se utilizó `ls`?** Para comprobar el contenido de las carpetas antes y después de las operaciones.

## 5. Conclusión

La práctica permitió reconocer y aplicar comandos básicos de Linux para consultar archivos, navegar entre directorios, crear copias, cambiar nombres, mover archivos y eliminar de manera controlada una copia de prueba. Se reforzó la importancia de verificar las rutas y el contenido de las carpetas antes y después de ejecutar operaciones que modifican los archivos.

**Evidencia digital:** archivo preparado para incorporarse al repositorio `estructura-ti`, dentro de la carpeta correspondiente a la Semana 02. La publicación en GitHub se realiza mediante la opción **Add file → Upload files**.
