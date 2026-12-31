# Clase 02 - Primeros comandos de Linux

## Identificación
- Nombre del estudiante: Celinda Luque
- Usuario de GitHub: celitaluque
- Entorno utilizado: WSL2 Ubuntu
- Estado: Ejecutado
- Ruta real de mi carpeta de práctica: `/home/vikinuk/ucps-s01-clase02`

## Registro de ejecución

### 1. Preparación del archivo del caso
**Propósito:** crear una carpeta para guardar el material y preparar `caso.txt`.

**Comandos ejecutados:**
```bash
mkdir -p ~/ucps-material-semana1
nano ~/ucps-material-semana1/caso.txt
cat ~/ucps-material-semana1/caso.txt
```

**Contenido y resultado observado:**
```text
Bodega El Barrio: dos cajas y una PC de administración usan archivos e inventario mediante un servidor y un router
```
El archivo se creó y su contenido se visualizó correctamente con `cat`.

### 2. Ubicación y navegación
**Comandos ejecutados:**
```bash
cd ~
pwd
ls
```

**Salida real observada:**
```text
/home/vikinuk
estructura-ti
ucps-material-semana1
```

**Explicación:** `cd ~` permite regresar al directorio personal; `pwd` muestra la ruta actual y `ls` lista los archivos y directorios del lugar.

### 3. Creación de directorios
**Comandos ejecutados:**
```bash
mkdir ucps-s01-clase02
cd ucps-s01-clase02
pwd
mkdir docs respaldo
ls
```

**Salidas reales:**
```text
/home/vikinuk/ucps-s01-clase02
docs  respaldo
```

**Explicación:** `mkdir` crea directorios. Se creó la carpeta principal `ucps-s01-clase02` y, dentro de ella, las carpetas `docs` y `respaldo`.

### 4. Entrada y salida de directorios
**Comandos ejecutados:**
```bash
cd docs
pwd
ls
```

Salida de `pwd`:
```text
/home/vikinuk/ucps-s01-clase02/docs
```
`ls` no mostró archivos porque `docs` todavía estaba vacía.

Al intentar regresar, se escribió primero `cd..` y se obtuvo este error:
```text
cd..: command not found
```
Se corrigió escribiendo un espacio:
```bash
cd ..
pwd
ls
```

Salida real:
```text
/home/vikinuk/ucps-s01-clase02
docs  respaldo
```

**Aprendizaje:** el comando correcto es `cd ..`, con un espacio. Permite subir al directorio padre.

### 5. Predicción y comprobación de la navegación
**Predicción antes de ejecutar:**
- `cd respaldo` ingresaría a la carpeta `respaldo`.
- `cd ..` regresaría a la carpeta superior, `ucps-s01-clase02`.

**Comprobación ejecutada:**
```bash
cd respaldo
pwd
ls
cd ..
pwd
ls
```

**Salidas reales:**
```text
/home/vikinuk/ucps-s01-clase02/respaldo
```
`ls` no mostró archivos en esa primera comprobación porque la carpeta estaba vacía. Después de `cd ..`, `pwd` mostró:
```text
/home/vikinuk/ucps-s01-clase02
```
Y `ls` mostró:
```text
docs  respaldo
```

**Resultado:** la predicción fue correcta.

### 6. Copia de archivos
**Comandos ejecutados:**
```bash
cp -i ~/ucps-material-semana1/caso.txt docs/caso.txt
ls docs
cp -i docs/caso.txt respaldo/caso-copia.txt
ls respaldo
ls docs
```

**Salidas reales:**
```text
# ls docs
caso.txt

# ls respaldo
caso-copia.txt

# ls docs
caso.txt
```

**Explicación:** `cp` copia un archivo. El primer argumento indica el origen y el segundo el destino. La opción `-i` solicita confirmación antes de sobrescribir un archivo existente. El archivo original permanece en su ubicación porque `cp` realiza una copia, no un movimiento.

### 7. Reto individual
**Situación:** copiar `docs/caso.txt` dentro de `respaldo` con el nombre `segundo-caso.txt`.

**Comando que propuse y ejecuté:**
```bash
cp -i docs/caso.txt respaldo/segundo-caso.txt
```

Luego ingresé a `respaldo` y ejecuté `ls`.

**Resultado observado:**
```text
caso-copia.txt  segundo-caso.txt
```

**¿Por qué sigue el original en `docs`?**

Porque `cp` crea una copia en el destino indicado y no elimina ni mueve el archivo de origen. Por eso `docs/caso.txt` continúa existiendo y se creó `respaldo/segundo-caso.txt`.

### 8. Comprobación final
**Comandos ejecutados:**
```bash
cd ..
ls docs
ls respaldo
cat respaldo/segundo-caso.txt
```

**Salidas reales:**
```text
# ls docs
caso.txt

# ls respaldo
caso-copia.txt  segundo-caso.txt

# cat respaldo/segundo-caso.txt
Bodega El Barrio: dos cajas y una PC de administración usan archivos e inventario mediante un servidor y un router
```

**Resultado:** se comprobó que `docs` conserva `caso.txt`, que `respaldo` contiene las dos copias y que `segundo-caso.txt` conserva el contenido esperado.

## Cierre
- **Diferencia entre `mkdir` y `cp`:** `mkdir` crea directorios; `cp` copia archivos o directorios.
- **Cómo confirmé el archivo y el commit en GitHub:** pendiente de completar después de subir `guia-linux.md` y verificar el archivo y el commit en GitHub.
- **Una duda:** No tuve dudas.
- **Si quedó pendiente, error o dificultad concreta:** durante la navegación escribí `cd..` sin espacio y Ubuntu respondió `command not found`. Lo corregí utilizando `cd ..`. La práctica en Ubuntu quedó ejecutada; falta publicar y verificar este archivo en GitHub.
