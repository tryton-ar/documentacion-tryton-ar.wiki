# Entidades

## Condición frente al IVA

Toda entidad, ya sea persona física o persona jurídica, tiene una categoría de acuerdo a su condición frente al IVA.

Las utilizadas actualmente son:
* Responsable Inscripto
* Sujeto Exento
* Consumidor Final
* Responsable Monotributo
* Sujeto No Categorizado
* Proveedor del Exterior
* Cliente del Exterior

La empresa emisora sólo puede ser una de estas:
* Responsable Inscripto
* Sujeto Exento
* Responsable Monotributo


## Identificación fiscal

El identificador fiscal de las entidades se compone de un **Tipo de documento** y un **Número**.

Los _Tipos de documento_ más utilizados son:
* CUIT
* CDI
* DNI
* LE
* LC
* CUIL
* Pasaporte
* CI Extranjera
* Otro

# Tipos de comprobante

El _Tipo de comprobante_ es una combinación de un **Comprobante** y su **Clase**.

## Comprobante

Los diferentes _comprobantes fiscales_ que se pueden emitir son:
* Factura
* Nota de Débito
* Nota de Crédito
* Recibo
* Liquidación
* Factura de Crédito Electrónica MiPyMEs (FCE)
* Nota de Débito Electrónica MiPyMEs (FCE)
* Nota de Crédito Electrónica MiPyMEs (FCE)
* Ticket
* Ticket Factura

## Clase

Las _clases de comprobantes_ son:
* A
* B
* C
* M
* E

La clase de un comprobante se obtiene según las siguientes reglas:

```
<emisor == "Responsable Inscripto">
    <receptor == "Responsable Inscripto">
        clase = "A"
    <receptor == "Cliente del Exterior">
        clase = "E"
    <default>
        clase = "B"
<default>
    clase = "C"
```

Es decir:
* Los emisores "Sujeto Exento" y "Responsable Monotributo" siempre emiten comprobantes clase **C**.
* Los emisores "Responsable Inscripto" emiten comprobantes **A**, **B** o **E** según la _condición frente al IVA del cliente_.

La clase **M** es sustituta de la **A** para algunas empresas que recién se inscriben y son fiscalizadas por la AFIP durante un período.

## Punto de venta

Un _punto de venta fiscal_ es un agrupador de comprobantes.

Los datos relevantes son:
* Número
* Tipo:
  * Electrónico
  * Manual
  * Controlador fiscal
* WS AFIP:
  * None
  * wsfe: Mercado interno
  * wsfex: Exportación
  * wsbfe: Bono Fiscal
* Comprobantes:
  * Tipo de comprobante (Ej: Factura A, Factura B, etc.)
  * Secuencia (Numeración exclusiva o compartida)

## Ejemplo de comprobante

Reuniendo los conceptos previos tenemos por ejemplo: **Factura A 0001-00001234**
* Comprobante: Factura
* Clase: A
* Punto de venta: 1
* Número comprobante: 1234

# Impuestos

Es importante distinguir entre dos tipos de impuestos, ya que en las ventas se informan por separado:
* IVA
* Otros tributos (Nacionales, Provinciales, Municipales, Internos, Otros)

## IVA

Los diferentes _IVAs_ son:
* [1] No Gravado (Tipo Fijo 0)
* [2] Exento (Tipo Fijo 0)
* [3] 0%
* [9] 2,50%
* [8] 5%
* [4] 10,50%
* [5] 21%
* [6] 27%

Que a su vez son clasificados como:
* No Gravado: 1
* Exento: 2
* Gravado: 3, 4, 5, 6, 8, 9

El _IVA_ es un impuesto asociados al producto o servicio vendido/comprado. La alícuota IVA de un producto/servicio es siempre la misma, es decir que no hay cambios en las reglas de aplicación o exención por cliente.

## Otros tributos

En esta categoría entran las percepciones e impuestos internos.

Es necesario clasificar estos _tributos_ como:
* [1] Nacional
* [2] Provincial
* [3] Municipal
* [4] Interno
* [99] Otro

Ejemplo de _Percepciones_ comunes son:
* Percepción de Impuesto a las Ganancias (Tipo Ninguno)
* Percepción de IVA (Tipo Ninguno)
* Percepción de Ingresos Brutos (Tipo Ninguno)

Para algunas _percepciones_ pueden haber reglas de aplicación/exención o diferentes alícuotas por cliente.

Sería útil indicar, cuando la jurisdicción del tributo sea Provincial o Municipal, a qué Provincia o Ciudad pertenece. Esto podría facilitar la automatización de reglas de aplicación. Aunque tal vez ya sea posible manejarlo manualmente con reglas de impuestos.

## Identificación de impuestos

Para solicitar la autorización de una factura o para informarla en los libros de IVA, es necesario obtener diferentes subtotales a partir de los impuestos involucrados. Para esto es necesario clasificar e identificar los impuestos de forma precisa.

Algunos de los subtotales necesarios son:
* Importe Neto no Gravado: sumatoria del importe total de las líneas cuyo IVA sea "No Gravado"
* Importe Exento: sumatoria del importe total de las líneas cuyo IVA sea "Exento"
* Importe Neto Gravado: sumatoria del importe neto de las líneas cuyo IVA sea "Gravado" (0% - 2,5% - 5% - 10,5% - 21% - 27%)
* IVA: sumatoria del impuesto de las líneas cuyo IVA sea "Gravado"
* Otros Tributos (Nacionales, Provinciales, Municipales, Internos, Otros): todos los impuestos que no sean IVA
* Importe de percepciones de impuestos Nacionales
* Importe de percepciones de impuestos Provinciales
* Importe de percepciones de impuestos Municipales
* Importe de impuestos internos

# Otros datos

## Monedas

Cada divisa tiene un Código AFIP

## Países

Cada país tiene un Código AFIP

## Unidades de medida

Cada unidad de medida tiene un Código AFIP


# Reportes

## Libro IVA Digital
https://www.afip.gob.ar/libro-iva-digital/ayuda/manuales.asp

## Libro IVA Ventas

## Libro IVA Compras

## Ventas por Tipo de comprobante y Condición frente al IVA


# Glosario:

* AFIP: Administración Federal de Ingresos Públicos
* IVA: Impuesto al Valor Agregado
* Percepción: "cobro" anticipado de algún impuesto provincial o nacional en la factura
