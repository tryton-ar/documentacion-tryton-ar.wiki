# Objective

Module with the functionalities and data necessary for the Argentine location:
* Standard chart of accounts
* Taxes
* Tax identification of parties
* Points of sale
* Types of invoices
* Reports for tax declaration

# Proposals

1. Add a Standard chart of accounts Template

2. Add field to **`account.tax`** model (and **`account.tax.template`**):

```
ar_afip_code = fields.Char('AFIP Code')
```

3. Add Tax codes Template

```
Ventas
   - IVA
     - Neto no Gravado
     - Exento
     - Neto Gravado
       - Neto 0%
       - Neto 2,5%
       - Neto 5%
       - Neto 10,5%
       - Neto 21%
       - Neto 27%
     - IVA
       - IVA 0%
       - IVA 2,5%
       - IVA 5%
       - IVA 10,5%
       - IVA 21%
       - IVA 27%
   - Otros tributos
     - Nacionales
       - Percepción de IVA
       - Percepción de Ganancias
     - Provinciales
       - Percepción de Ingresos Brutos
     - Municipales
     - Internos
     - Otros

Compras
   - IVA
     - Neto no Gravado
     - Exento
     - Neto Gravado
       - Neto 0%
       - Neto 2,5%
       - Neto 5%
       - Neto 10,5%
       - Neto 21%
       - Neto 27%
     - IVA
       - IVA 0%
       - IVA 2,5%
       - IVA 5%
       - IVA 10,5%
       - IVA 21%
       - IVA 27%
   - Otros tributos
     - Nacionales
       - Percepción de IVA
       - Percepción de Ganancias
     - Provinciales
       - Percepción de Ingresos Brutos
     - Municipales
     - Internos
     - Otros
```

4. Add field to **`party.party`** model:

```
ar_vat_regime = fields.Selection([
    ('RI', 'Responsable Inscripto'),
    ('EX', 'Sujeto Exento'),
    ('CF', 'Consumidor Final'),
    ('MO', 'Responsable Monotributo'),
    ('NC', 'Sujeto No Categorizado'),
    ('PE', 'Proveedor del Exterior'),
    ('CE', 'Cliente del Exterior'),
    ], 'VAT Regime')
```

5. Add options to the **`type`** field in **`party.identifier`** model:
```
('ar_cuit', 'CUIT'),
('ar_foreign', 'CUIT País'),
('ar_dni', 'DNI'),
```

6. New model "Invoice type" **`account.invoice.type`** (this could be partially in a more generic module)

```
code = fields.Char('Code')
name = fields.Char('Name')
ar_kind = fields.Selection([
    ('A', 'A'),
    ('B', 'B'),
    ('C', 'C'),
    ('M', 'M'),
    ('E', 'E'),
    ], 'Kind')
```

7. Add fields to **`account.journal`** model (this could be partially in a more generic module)
```
invoice_types = fields.One2Many('account.journal.invoice_type', 'journal',
    'Invoice types')
ar_pos_number = fields.Char('POS Number',
    states={'invisible': Eval('type') != 'revenue'})
ar_pos_type = fields.Selection([
    ('manual', 'Manual'),
    ('electronic', 'Electronic'),
    ('fiscal_printer', 'Fiscal Printer'),
    ], 'POS Type'
    states={'invisible': Eval('type') != 'revenue'})
```

8. New model "Journal Invoice type" **`account.journal.invoice_type`** (this could be in a more generic module)

```
journal = fields.Many2One('account.journal', 'Journal')
invoice_type = fields.Many2One('account.invoice.type', 'Invoice type')
sequence = fields.Many2One('ir.sequence', 'Sequence')
```

9. Add fields to **`account.invoice`** model (this could be partially in a more generic module)
```
invoice_type = fields.Many2One('account.invoice.type', 'Invoice type',
    domain=[('ar_kind', '=', Eval('ar_invoice_type_kind'))])
ar_party_vat_regime = fields.Selection()  # get from party.ar_vat_regime
ar_invoice_type_kind = fields.Function(fields.Selection()):
    if self.company_party.ar_vat_regime == 'Responsable Inscripto':
        if self.party.ar_vat_regime == 'Responsable Inscripto':
            return 'A'
        elif self.party.ar_vat_regime == 'Cliente del Exterior':
            return 'E'
        else:
            return 'B'
    else:
        return 'C'
```

10. Add logic in **`account.invoice`**:
* if the journal has invoice types, then the `invoice_type` field is required (or could be always required in sales)
* according to the customer's VAT regime (`ar_party_vat_regime`) we will obtain the correct invoice class (A, B, E, etc.)
* according to the invoice class, the types of invoices in the journal are filtered (`ar_kind`)
* once we have the invoice_type we can search the journal for the sequence to use (`account.journal.invoice_type`)
