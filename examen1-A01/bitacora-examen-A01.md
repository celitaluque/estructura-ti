# EXAMEN 1 – COMPUCENTER

**Código:** A01  
**Entorno:** Ubuntu WSL2  
**Usuario Linux:** vikinuk  
**Repositorio:** estructura-ti  
**Rama:** main  
**Estado:** Actividades 1 a 6 ejecutadas; entrega Git pendiente.

## 1. Preparar el espacio

### Antes y predicción
El repositorio estaba clonado en Ubuntu y no existía la carpeta del examen. Se esperaba crear un espacio independiente con tres subcarpetas.

### Comandos y salida real
```
mkdir -p examen1-A01/entrada examen1-A01/salida examen1-A01/backup
cd examen1-A01
ls
```

Resultado observado:
```text
backup  entrada  salida
```

### Después y explicación
Se creó la carpeta examen1-A01 con las subcarpetas entrada, salida y backup. La organización permite separar los archivos originales, los resultados y las copias de seguridad.

## 2. Crear el registro

### Antes y predicción
No existía el archivo entrada/ordenes.txt. Se esperaba crear un registro con cinco órdenes de mantenimiento.

### Comandos y salida real
```
nano entrada/ordenes.txt
cat entrada/ordenes.txt
```

Resultado observado:
```text
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

### Después y explicación
Se creó el archivo con las cinco órdenes solicitadas. El comando cat permitió visualizar y verificar su contenido.

## 3. Obtener las órdenes pendientes

### Antes y predicción
El archivo original contenía cinco órdenes. Se esperaba extraer únicamente aquellas cuyo estado fuera PENDIENTE, sin modificar el archivo original.

### Comandos y salida real
```bash
grep "PENDIENTE" entrada/ordenes.txt > salida/pendientes.txt
cat salida/pendientes.txt
```

Resultado observado:
```text
OT01|PC|RAM|PENDIENTE
OT203|PC|FUENTE|PENDIENTE
```

### Después y explicación
Se obtuvo un archivo con dos órdenes pendientes: OT201 y OT203. El comando grep buscó las líneas que contienen la palabra PENDIENTE. El operador > redirigió el resultado al archivo de salida, reemplazando su contenido anterior si existía. El archivo original se conservó sin modificaciones.

## 4. Conservar un respaldo

### Antes y predicción
El archivo original contenía cinco órdenes. Se esperaba generar una copia de seguridad y renombrarla sin eliminar el archivo de entrada.

### Comandos y salida real
```bash
cp -i entrada/ordenes.txt backup/ordenes-copia.txt
mv -i backup/ordenes-copia.txt backup/ordenes-respaldo.txt
cat backup/ordenes-respaldo.txt
ls -l entrada backup
```

Resultado observado:
- El respaldo mostró las cinco órdenes originales.
- En backup apareció ordenes-respaldo.txt.
- En entrada continuó existiendo ordenes.txt.
- Ambos archivos mostraron propietario vikinuk y grupo vikinuk.

### Después y explicación
Se conservó una copia de seguridad con las cinco órdenes. cp copia el archivo sin eliminar el origen, mientras que mv cambia el nombre o la ubicación del archivo indicado.

## 5. Cambiar y explicar permisos

### Antes y predicción
El archivo salida/pendientes.txt estaba creado. Se esperaba restringir primero el acceso con el modo 600 y después permitir lectura al grupo mediante el modo 640.

### Comandos y salida real
```bash
chmod 600 salida/pendientes.txt
ls -l salida/pendientes.txt
chmod 640 salida/pendientes.txt
ls -l salida/pendientes.txt
```

Resultado observado para 600:
```text
-rw------- 1 vikinuk vikinuk 49 pendientes.txt
```

Resultado observado para 640:
```text
-rw-r----- 1 vikinuk vikinuk 49 pendientes.txt
```

### Después y explicación
El propietario vikinuk conserva lectura y escritura. Con el permiso 600, el grupo y otros usuarios no tienen acceso. Con 640, el grupo obtiene permiso de lectura, mientras que los demás continúan sin acceso.

El contenido del archivo no cambia al modificar los permisos. El propietario y grupo reales son vikinuk.

## 6. Interpretar acceso por roles

### Antes y predicción
Se presentó un archivo de ejemplo con los permisos -rw-rw----, cuyo propietario es tecnico y cuyo grupo es cc_taller. Se analizaron los permisos de los usuarios indicados en el enunciado, sin crear cuentas ni ejecutar comandos ficticios.

### Comandos y salida real
No se ejecutaron comandos. Esta actividad consistió en interpretar el caso propuesto.

### Después y explicación

**a) ¿Quién puede leer y escribir?**

- tecnico: puede leer y escribir porque es el propietario.
- tecnico02: puede leer y escribir porque pertenece al grupo cc_taller.
- ventas01: no tiene acceso porque no es propietario ni pertenece al grupo.

**b) ¿Qué sucede si el modo cambia de 660 a 640?**

El propietario conserva lectura y escritura. El grupo pierde el permiso de escritura, pero conserva la lectura. Por tanto, tecnico02 pasa de poder leer y escribir a solamente leer.

**c) ¿Qué hace sudo chown supervisor:cc_taller orden.txt?**

Cambia el propietario del archivo a supervisor y establece cc_taller como grupo. La diferencia es que chmod modifica los permisos de acceso, mientras que chown modifica el propietario y/o el grupo.

No se crearon usuarios ficticios ni se ejecutó la orden de ejemplo.

## 7. Registrar y entregar

### Antes y predicción
Los archivos estaban guardados localmente y todavía no se había creado un commit. Se esperaba preparar únicamente la bitácora y el archivo de pendientes para registrar la entrega con Git.

### Comandos y salida real
```bash
git status
```

Resultado observado:
```text
On branch main

No commits yet

Untracked files:
nothing added to commit but untracked files present
```

### Después y explicación
Git confirmó que el repositorio trabaja en la rama main y que todavía no existen commits. Los archivos están presentes localmente, pero falta agregarlos, crear el commit y realizar el envío a GitHub. Esta actividad queda pendiente hasta completar esas operaciones.

## Cierre

**Qué conservé y qué cambió:** Se conservó el archivo original con cinco órdenes. Se generó un listado independiente con las dos órdenes pendientes y una copia de respaldo con los cinco registros. También se modificaron los permisos del archivo de pendientes.

**Qué quedó pendiente:** Preparar los dos archivos solicitados con Git, crear el commit, registrar su identificador y verificar su publicación en GitHub.

**Incidencia técnica:** Durante la comprobación de permisos se escribió inicialmente una ruta con la extensión incompleta .tx. Se corrigió a .txt y la comprobación se realizó correctamente.

**Enlace de entrega:** Pendiente de verificar después del push.

**Identificador del commit:** Pendiente.
