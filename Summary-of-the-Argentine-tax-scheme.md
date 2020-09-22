# Parties

## VAT Regime

Every party, whether it is a natural person or a legal person, has a category according to the VAT treatment.

Those currently used are:
* Responsable Inscripto
* Sujeto Exento
* Consumidor Final
* Responsable Monotributo
* Sujeto No Categorizado
* Proveedor del Exterior
* Cliente del Exterior

The issuing company can only be one of these:
* Responsable Inscripto
* Sujeto Exento
* Responsable Monotributo

## Fiscal identification

The fiscal identifier of the parties consists of a **Document type** and a **Number**.

The most used _Document types_ are:
* CUIT
* CDI
* DNI
* LE
* LC
* CUIL
* Pasaporte
* CI Extranjera
* Otro


# Invoice types

The _Invoice type_ is a combination of a **Document** and its **Class**.

## Document

The different _fiscal documents_ that can be issued are:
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

## Class

The _classes_ are:
* A
* B
* C
* M
* E

The class of a document is obtained according to the following rules:

```
<issuer == "Responsable Inscripto">
    <receiver == "Responsable Inscripto">
        class = "A"
    <receiver == "Cliente del Exterior">
        class = "E"
    <default>
        class = "B"
<default>
    class = "C"
```

That is to say:
* The "Sujeto Exento" and "Responsable Monotributo" issuers always issue class **C** documents.
* The "Responsable Inscripto" issuers issue **A**, **B** or **E** documents according to the _customer's VAT Regime_.

Class **M** is a substitute for **A** for some companies that have just registered and are controlled by the AFIP for a period.

## Point of sale

A _fiscal point of sale_ is an invoice grouper.

The relevant data are:
* Number
* Type:
  * Electronic 
  * Manual
  * Fiscal Printer
* WS AFIP:
  * None
  * wsfe: Internal market
  * wsfex: Export
  * wsbfe: Fiscal Bond
* Invoice types:
  * Invoice type (Ex: Factura A, Factura B, etc.)
  * Sequence (Exclusive or Shared Numbering)

## Invoice type example

Gathering the previous concepts we have for example: **Factura A 0001-00001234**
* Document: Factura
* Class: A
* Point of sale: 1
* Document number: 1234

# Taxes

It is important to distinguish between two types of taxes, since they are reported separately in sales:
* VAT
* Other tributes (National, Provincial, Municipal, Internal, Others)

## VAT

The different _VATs_ are:
* [1] No Gravado (Fixed 0)
* [2] Exento (Fixed 0)
* [3] 0%
* [9] 2,50%
* [8] 5%
* [4] 10,50%
* [5] 21%
* [6] 27%

Which at the same time are classified as:
* No Gravado: 1
* Exento: 2
* Gravado: 3, 4, 5, 6, 8, 9

The _VAT_ is a tax associated with the product or service sold/purchased. The VAT rate of a product/service is always the same, that is, there are no changes in the application rules or exemption per customer.

## Other tributes

In this category are the perceptions and internal taxes.

It is necessary to classify these _tributes_ as:
* [1] Nacional
* [2] Provincial
* [3] Municipal
* [4] Interno
* [99] Otro

Examples of common _Perceptions_ are:
* Percepción de Impuesto a las Ganancias
* Percepción de IVA
* Percepción de Ingresos Brutos

For some _perceptions_ there may be application/exemption rules or different rates per customer.

It would be useful to indicate, when the jurisdiction of the tax is Provincial or Municipal, to which Province or City it belongs. This could make it easier to automate application rules. Although it may already be possible to handle it manually with tax rules.

## Tax identification

To request the authorization of an invoice or to report it in the VAT books, it is necessary to obtain different subtotals from the taxes involved. For this it is necessary to classify and identify taxes accurately.

Some of the required subtotals are:
* Not Taxed Net Amount: sum of the total amount of the lines whose VAT is "No Gravado"
* Exempt Amount: sum of the total amount of the lines whose VAT is "Exento"
* Taxed Net Amount: sum of the net amount of the lines whose VAT is "Gravado" (0% - 2.5% - 5% - 10.5% - 21% - 27%)
* VAT: sum of the tax of the lines whose VAT is "Gravado"
* Other tributes (National, Provincial, Municipal, Internal, Others): all taxes other than VAT
* Amount of National Tax Perceptions
* Amount of Provincial Tax Perceptions
* Amount of Municipal Tax Perceptions
* Internal tax amount

# Other data

## Currencies

Each currency has an AFIP Code

## Countries

Each country has an AFIP Code

## Units of measure

Each unit of measure has an AFIP Code


# Reports

## Libro IVA Digital (Digital VAT Book)
https://www.afip.gob.ar/libro-iva-digital/ayuda/manuales.asp

## Libro IVA Ventas (Sales VAT Book)

## Libro IVA Compras (Purchase VAT Book)

## Sales per Document type and VAT Regime


# Glossary

* AFIP: Administración Federal de Ingresos Públicos
* IVA: Impuesto al Valor Agregado (VAT)
* Perception: anticipated "collection" of a provincial or national tax on the invoice.