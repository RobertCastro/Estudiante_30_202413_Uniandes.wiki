# Diseño ETL
El diseño propuesto se encuentra en el archivo [DiseñoETL.pdf
](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/blob/main/Entrega-Disenar-construir-proceso-ETL/Dise%C3%B1oETL.pdf)

El diseño del proceso ETL (Extracción, Transformación y Carga) para la bodega de datos de WWImporters se ha estructurado para garantizar la integridad y consistencia de la información almacenada. Comenzando con la dimensión Proveedor, se han seleccionado e incluido campos esenciales como el identificador del proveedor, el nombre, la categoría y los datos de contacto principales, no se han incluido campos redundantes o no esenciales. Las transformaciones aplicadas, que incluyen la corrección de errores comunes y la estandarización de formatos, aseguran una dimensión limpia y lista para análisis. Para la dimensión TipoTransacción, el proceso ETL se ha simplificado, asegurando que los tipos de transacciones estén debidamente identificados y normalizados, minimizando el riesgo de inconsistencias. La dimensión Fecha ha sido desglosada en componentes útiles como día, mes, año y número de semana ISO, proporcionando flexibilidad y precisión en los análisis temporales.

La tabla de hechos Hecho_Movimiento ha sido diseñada para consolidar y relacionar las transacciones con las dimensiones relevantes, incluyendo solo los campos necesarios y aplicando transformaciones para mantener la coherencia de los datos. Este enfoque garantiza que la tabla de hechos proporcione una visión integral y fiable de los movimientos de inventario. En conjunto, el diseño ETL robusto y optimizado permite a WWImporters realizar análisis detallados y tomar decisiones informadas basadas en datos precisos y limpios, mejorando la eficiencia operativa y la capacidad de respuesta ante cambios en el entorno empresarial.

# Implementación del ETL

El Notebook para el desarrollo de la actividad se encuentra en el siguiente link:
[Entrega-Disenar-construir-proceso-ETL](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/tree/main/Entrega-Disenar-construir-proceso-ETL) 