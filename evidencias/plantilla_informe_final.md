# Informe final del artefacto

## 1. Nombre del proyecto
Artefacto del entorno: reporte rural automático.

## 2. Problema contextual
La comunidad rural necesitaba analizar miles de registros de producción (leche, maíz, yuca, huevos y queso) para calcular totales, ingresos estimados y detectar datos inválidos. El proyecto resuelve este problema generando un reporte automático a partir de archivos CSV grandes.

## 3. Entorno utilizado
- IDE o editor: Visual Studio Code  
- Versión de Python: 3.x (verificada con `python --version`)  
- Sistema operativo: Windows 10  

## 4. Comandos ejecutados
```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/02_reporte_rural_CON_ERRORES.py
python src/03_pruebas_reporte.py
```

## 5. Resultado obtenido

Se generó el archivo `output/reporte_rural.txt`.  
Este reporte contiene:  
- Totales de producción por producto.  
- Ingresos estimados por producto.  
- La finca con mayor ingreso.  
- Número de registros inválidos detectados.  

---

## 6. Errores corregidos

Principales errores solucionados:  
- Ruta incorrecta del archivo CSV (`produccion.csv` → `produccion_rural.csv`).  
- Carpeta de salida mal nombrada (`outputs/` → `output/`).  
- Variable de retorno inexistente en `leer_csv` (`registros` → `filas`).  
- Conversión numérica sin validación (se agregó manejo de vacíos y excepciones).  
- Formato de fecha incorrecto (`%d/%m/%Y` → `%Y-%m-%d`).  
- Columna mal escrita (`cantida` → `cantidad`).  
- Registros negativos aceptados como válidos (se descartaron).  
- Acumulación incorrecta de cantidades (se corrigió con `+=`).  
- Variable inexistente en el return (`finca_mas_alta` → `finca_mayor`).  
- Función mal llamada (`analizar_productos` → `analizar_por_producto`).  
- Carpeta de salida no creada antes de escribir (se agregó `mkdir`).  
- Texto del título y de registros inválidos ajustado para pasar las pruebas.  

---

## 7. Comparación técnica del entorno

| Criterio | Pregunta guía | Valoración 1 a 5 | Justificación técnica |
|---|---|---:|---|
| Funcionalidad | ¿El entorno permitió abrir el proyecto, editar código, ejecutar scripts, leer CSV y generar reportes? | 5 | Se pudo abrir, editar y ejecutar todo correctamente. |
| Compatibilidad | ¿Funcionó con el equipo disponible, el sistema operativo y Python? | 5 | Compatible con Windows y Python estándar. |
| Costo | ¿Se pudo trabajar con herramientas gratuitas o de bajo costo? | 5 | VS Code y Python son gratuitos. |
| Facilidad de uso | ¿Fue fácil encontrar terminal, archivos, errores y resultados? | 5 | Todo fue accesible y claro en VS Code. |
| Rendimiento | ¿El entorno pudo procesar miles de registros sin bloquearse? | 4 | Procesó bien los CSV grandes, con tiempos razonables. |
| Depuración | ¿Los mensajes de error ayudaron a corregir el programa? | 5 | Los mensajes de Python guiaron cada corrección. |
| Organización | ¿La estructura de carpetas facilitó comprender el proyecto? | 5 | La separación en carpetas hizo más fácil ubicar cada recurso. |
| Recomendación final | ¿Recomendarías este entorno para proyectos similares? | 5 | Sí, por ser gratuito, fácil de usar y confiable. |

---

## 8. Conclusión

Recomiendo este entorno para proyectos de análisis de datos rurales porque combina herramientas gratuitas, facilidad de uso, buena compatibilidad y mensajes de error claros que facilitan la depuración. Además, la organización en carpetas permite mantener el proyecto ordenado y profesional, lo que lo hace ideal para estudiantes y comunidades educativas.
