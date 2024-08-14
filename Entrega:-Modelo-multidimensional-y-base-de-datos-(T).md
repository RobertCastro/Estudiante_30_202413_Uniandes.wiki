# MovilidadALPES
## Modelo multidimensional propuesto


![Modelo multidimensional MovilidadALPES](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/21f130ac-bcc9-4848-a7ca-e4bb99ddcfb7)


* El modelo multidimensional propuesto tiene como objetivo analizar los siniestros de tránsito registrados por la Secretaría de Movilidad de los Alpes, permitiendo una visión integral de los incidentes desde varias perspectivas: actores involucrados, infraestructura, causas, gravedad, entorno, y tiempo. Cada dimensión proporciona detalles adicionales y contexto para los siniestros.

* La dimensión Tiempo incluye tanto la fecha completa como sus componentes individuales (día, mes, año, hora) para permitir una flexibilidad y granularidad en el análisis temporal. Facilitando consultas y análisis detallados, como agrupar siniestros por día, mes, año o incluso hora, y detectar patrones temporales específicos.

* Cada siniestro se relaciona específicamente en cada dimensión, permitiendo un análisis detallado de los incidentes.

* Con el modelo multidimensional propuesto se puede responder a las preguntas planteadas por La Secretaría.

# Modelo ROLAP caso movimientos WWImporters

## Script SQL ajustado de creación de tablas 
```sql
-- Crear la tabla Fecha
CREATE TABLE Fecha (
    ID_Fecha INT PRIMARY KEY,
    Fecha DATE,
    Dia TINYINT,
    Mes VARCHAR(20),
    Anio SMALLINT,
    Numero_semana_ISO TINYINT
);

-- Crear la tabla Producto
CREATE TABLE Producto (
    ID_Producto_DWH SMALLINT PRIMARY KEY,
    ID_Producto_T SMALLINT,
    Nombre VARCHAR(100),
    Marca VARCHAR(30),
    Color VARCHAR(10),
    Necesita_refrigeracion BOOLEAN,
    Dias_tiempo_entrega SMALLINT,
    cantidad_por_salida INT,
    Precio_minorista_recomendado FLOAT,
    Impuesto FLOAT,
    Precio_unitario FLOAT
);

-- Crear la tabla Proveedor
CREATE TABLE Proveedor (
    ID_Proveedor_DWH INT PRIMARY KEY,
    ID_Proveedor_T INT,
    Nombre VARCHAR(20),
    Categoria VARCHAR(20),
    Contacto_principal VARCHAR(30),
    Dias_pago INT,
    Codigo_postal INT
);

-- Crear la tabla TipoTransaccion
CREATE TABLE TipoTransaccion (
    ID_Tipo_transaccion_DWH SMALLINT PRIMARY KEY,
    ID_Tipo_transaccion_T SMALLINT,
    Tipo VARCHAR(20)
);
```

## Entregable CREATE
### Crear tabla Cliente 
```sql
-- Crear la tabla Cliente
CREATE TABLE Cliente (
    ID_Cliente_DWH INT PRIMARY KEY,
    ID_Cliente_T INT,
    Nombre VARCHAR(100),
    ClienteFactura VARCHAR(100),
    ID_CiudadEntrega_DWH INT,
    LimiteCredito FLOAT,
    FechaAperturaCuenta DATE,
    DiasPago INT,
    NombreGrupoCompra VARCHAR(100),
    NombreCategoria VARCHAR(100)
);
```
<details>
  <summary>Evidencia</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/e2a46e5e-ac43-408a-9ebb-0ea409027663">
</details>

### Crear tabla Movimiento
```sql
-- Crear la tabla Hecho_Movimiento
CREATE TABLE Hecho_Movimiento (
    ID_Fecha INT,
    ID_Producto_DWH SMALLINT,
    ID_Proveedor_DWH INT,
    ID_Cliente_DWH INT,
    ID_Tipo_transaccion_DWH SMALLINT,
    Cantidad INT,
    PRIMARY KEY(ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_transaccion_DWH),
    FOREIGN KEY (ID_Fecha) REFERENCES Fecha(ID_Fecha),
    FOREIGN KEY (ID_Producto_DWH) REFERENCES Producto(ID_Producto_DWH),
    FOREIGN KEY (ID_Proveedor_DWH) REFERENCES Proveedor(ID_Proveedor_DWH),
    FOREIGN KEY (ID_Cliente_DWH) REFERENCES Cliente(ID_Cliente_DWH),
    FOREIGN KEY (ID_Tipo_transaccion_DWH) REFERENCES TipoTransaccion(ID_Tipo_transaccion_DWH)
);
```

<details>
  <summary>Evidencia</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/e04d3f7b-03c8-4215-8b97-b05e520ac6a0">
</details>


## Entregable INSERT
```sql
-- Insertar registros en la tabla Cliente
INSERT INTO Cliente (ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra, NombreCategoria)
VALUES
(1, 1001, 'Cliente Uno', 'Factura Uno', 101, 5000.00, '2022-01-15', 30, 'Grupo A', 'Categoria 1'),
(2, 1002, 'Cliente Dos', 'Factura Dos', 102, 10000.00, '2022-02-20', 45, 'Grupo B', 'Categoria 2'),
(3, 1003, 'Cliente Tres', 'Factura Tres', 103, 15000.00, '2022-03-25', 60, 'Grupo C', 'Categoria 3'),
(4, 1004, 'Cliente Cuatro', 'Factura Cuatro', 104, 20000.00, '2022-04-30', 30, 'Grupo D', 'Categoria 4'),
(5, 1005, 'Cliente Cinco', 'Factura Cinco', 105, 25000.00, '2022-05-05', 90, 'Grupo E', 'Categoria 5');

-- Insertar registros en la tabla Producto
INSERT INTO Producto (ID_Producto_DWH, ID_Producto_T, Nombre, Marca, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Impuesto, Precio_unitario)
VALUES
(1, 1001, 'Producto Uno', 'Marca A', 'Rojo', TRUE, 5, 10, 15.00, 1.50, 10.00),
(2, 1002, 'Producto Dos', 'Marca B', 'Azul', FALSE, 3, 20, 25.00, 2.00, 20.00),
(3, 1003, 'Producto Tres', 'Marca C', 'Verde', TRUE, 7, 15, 30.00, 2.50, 25.00),
(4, 1004, 'Producto Cuatro', 'Marca D', 'Amarillo', FALSE, 2, 25, 20.00, 3.00, 15.00),
(5, 1005, 'Producto Cinco', 'Marca E', 'Negro', TRUE, 10, 5, 50.00, 1.00, 30.00);

-- Insertar registros en la tabla Proveedor
INSERT INTO Proveedor (ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_principal, Dias_pago, Codigo_postal)
VALUES
(1, 1001, 'Proveedor Uno', 'Categoria A', 'Contacto A', 30, 12345),
(2, 1002, 'Proveedor Dos', 'Categoria B', 'Contacto B', 45, 67890),
(3, 1003, 'Proveedor Tres', 'Categoria C', 'Contacto C', 60, 11223),
(4, 1004, 'Proveedor Cuatro', 'Categoria D', 'Contacto D', 90, 44556),
(5, 1005, 'Proveedor Cinco', 'Categoria E', 'Contacto E', 120, 77889);

-- Insertar registros en la tabla Fecha con diferentes años y meses
INSERT INTO Fecha (ID_Fecha, Fecha, Dia, Mes, Anio, Numero_semana_ISO)
VALUES
(20220101, '2022-01-01', 1, 'Enero', 2022, 1),
(20220201, '2022-02-01', 1, 'Febrero', 2022, 5),
(20220301, '2022-03-01', 1, 'Marzo', 2022, 9),
(20230401, '2023-04-01', 1, 'Abril', 2023, 13),
(20230501, '2023-05-01', 1, 'Mayo', 2023, 17);

-- Insertar registros en la tabla TipoTransaccion
INSERT INTO TipoTransaccion (ID_Tipo_transaccion_DWH, ID_Tipo_transaccion_T, Tipo)
VALUES
(1, 1001, 'Compra'),
(2, 1002, 'Venta'),
(3, 1003, 'Devolución'),
(4, 1004, 'Transferencia'),
(5, 1005, 'Ajuste');

-- Insertar registros en la tabla Hecho_Movimiento
INSERT INTO Hecho_Movimiento (ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_transaccion_DWH, Cantidad)
VALUES
(20220101, 1, 1, 1, 1, 100),
(20220201, 2, 2, 2, 2, 200),
(20220301, 3, 3, 3, 3, 300),
(20230401, 4, 4, 4, 4, 400),
(20230501, 5, 5, 5, 5, 500);

```

<details>
  <summary>Fecha</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/c8e4d54e-8648-4b1f-ab85-952c6efc90e4">
</details>

<details>
  <summary>Producto</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/830c6325-2755-48bc-afee-f79d1143b958">
</details>

<details>
  <summary>Proveedor</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/d9ba6c2b-c930-4a00-abd5-ee856fe4d5cf">
</details>

<details>
  <summary>Cliente</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/4c4e4130-af4c-4440-bc2d-bbcc18ec7e22">
</details>

<details>
  <summary>Hecho_Movimiento</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/1062775a-d349-482b-a15d-cb4bfae0ff6a">
</details>

<details>
  <summary>TipoTransaccion</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/54d5faa9-705c-4ddc-b051-328f10b81c6a">
</details>


## Entregable SELECT
```sql
USE Estudiante_30_202413;

-- Consultar datos de movimiento por cliente, proveedor y tipo de transacción dentro de un rango de fechas
SELECT
    h.ID_Fecha,
    f.Fecha,
    c.Nombre AS Nombre_Cliente,
    p.Nombre AS Nombre_Proveedor,
    t.Tipo AS Tipo_Transaccion,
    h.Cantidad
FROM
    Hecho_Movimiento h
JOIN
    Cliente c ON h.ID_Cliente_DWH = c.ID_Cliente_DWH
JOIN
    Proveedor p ON h.ID_Proveedor_DWH = p.ID_Proveedor_DWH
JOIN
    TipoTransaccion t ON h.ID_Tipo_transaccion_DWH = t.ID_Tipo_transaccion_DWH
JOIN
    Fecha f ON h.ID_Fecha = f.ID_Fecha
WHERE
    f.Fecha BETWEEN '2022-01-01' AND '2023-04-04'
ORDER BY
    f.Fecha;

```
<details>
  <summary>Evidencia</summary>
  <img src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/08c1b259-5682-43bd-9914-ebf210f57c44">
</details>

## Entregable EJECUTAR

![image](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_30_202413/assets/142275813/ccc81f12-ceec-4671-b446-5b0490113b1c)

Con el proceso realizado y al obtener datos detallados de movimientos de inventario asociados a clientes, proveedores y tipos de transacciones dentro de un rango de fechas específico nos puede proporcionar una visión integral de las operaciones comerciales, con esto, podría facilitar el monitoreo de las cantidades de productos y la identificación de patrones de compra, venta, devolución y transferencia. Además, ayudaría a evaluar la relación comercial con clientes y proveedores, tomando decisiones informadas sobre políticas de venta y devolución.

Los resultados obtenidos permiten identificar tendencias temporales y patrones en las transacciones, como un incremento en la cantidad de unidades movidas a lo largo de los meses. Esta información es valiosa y se podría planificar campañas de marketing, ajustar la producción y mejorar procesos logísticos.





