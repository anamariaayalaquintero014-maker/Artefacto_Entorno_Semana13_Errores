# Bitácora técnica de errores

## Datos del estudiante

Nombre: Ana  
Grupo: jornada noche  
Fecha: 25/06/2026  
Entorno utilizado: Visual Studio Code + Python  
Sistema operativo: Windows 10  



## Registro de errores corregidos

| Nº | Error encontrado | Mensaje mostrado por Python | Línea o bloque | Causa identificada | Solución aplicada | Cómo verifiqué que funcionó |
|---:|------------------|-----------------------------|----------------|--------------------|------------------|-----------------------------|
| 1 | Ruta incorrecta del CSV | FileNotFoundError: 'produccion.csv' no existe | Bloque 1 | Nombre de archivo mal escrito | Cambié a `produccion_rural.csv` | El script pudo leer el archivo sin error |
| 2 | Carpeta de salida equivocada | FileNotFoundError: 'outputs/' no existe | Bloque 1 | Carpeta mal nombrada | Cambié a `output/` | El reporte se generó en la carpeta correcta |
| 3 | Variable de retorno inexistente | NameError: name 'registros' is not defined | Bloque 2 | Se retornaba una variable que no existía | Retorné `filas` en lugar de `registros` | El CSV se cargó correctamente |
| 4 | Conversión numérica sin validación | ValueError: could not convert string to float | Bloque 3 | No se manejaban valores vacíos o inválidos | Agregué validación con `try/except` | Los datos inválidos se descartaron sin romper el programa |
| 5 | Formato de fecha incorrecto | ValueError: time data '2024-06-01' does not match format | Bloque 4 | Se usaba `%d/%m/%Y` en vez de `%Y-%m-%d` | Ajusté el formato correcto | Las fechas se validaron bien |
| 6 | Columna mal escrita | KeyError: 'cantida' | Bloque 5 | Nombre de columna incorrecto | Cambié a `cantidad` | El script reconoció la columna y procesó los datos |
| 7 | Regla de limpieza incorrecta | Datos negativos aceptados como válidos | Bloque 5 | Condición mal planteada | Ajusté para que negativos sean inválidos | Los registros inválidos se separaron correctamente |
| 8 | Acumulación incorrecta | Totales no sumaban | Bloque 6 | Se asignaba en vez de acumular | Usé `+= cantidad` | Los totales por producto se calcularon bien |
| 9 | Variable inexistente en return | NameError: 'finca_mas_alta' is not defined | Bloque 7 | Nombre de variable incorrecto | Cambié a `finca_mayor` | El cálculo de finca mayor ingreso funcionó |
| 10 | Función mal llamada | NameError: 'analizar_productos' is not defined | Bloque 9 | Nombre de función incorrecto | Cambié a `analizar_por_producto` | El programa ejecutó todo sin errores |
| 11 | Carpeta de salida no creada | FileNotFoundError al escribir reporte | Bloque 8 | No se creaba la carpeta antes de escribir | Agregué `mkdir(parents=True, exist_ok=True)` | El archivo `reporte_rural.txt` se generó correctamente |

---

## Reflexión técnica

1. **¿Cuál fue el error más difícil de corregir?**  
   El de acumulación de cantidades, porque al inicio parecía que sumaba bien, pero en realidad estaba reemplazando valores.

2. **¿Qué aprendiste sobre lectura de errores en la terminal?**  
   Que los mensajes de Python son pistas claras: dicen la línea y el tipo de error, lo que ayuda a encontrar rápido la causa.

3. **¿Por qué es importante probar después de cada cambio?**  
   Porque así confirmas que la corrección funciona y no introduces nuevos errores en otras partes del código.

4. **¿Qué ventaja tiene organizar el proyecto en carpetas?**  
   Facilita encontrar los archivos, separar datos, código, evidencias y reportes, y hace que el proyecto sea más profesional y entendible.
