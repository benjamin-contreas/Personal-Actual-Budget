# Personal Actual Budget

Finanzas personales y de un hogar sobre Actual Budget autoalojado, más una capa propia para que el hogar registre y consulte sus gastos compartidos.

## Lenguaje

### Personas y roles

**Hogar**:
El grupo de personas que comparte gastos y cuentas fijas.
_Evitar_: familia, casa; "Hogar" a secas para referirse al software

**Administrador**:
La única persona con acceso a Actual, a todos los **Presupuestos** y a la infraestructura.
_Evitar_: dueño, admin, usuario

**Miembro del hogar**:
Persona del **Hogar** que solo usa la **Capa Hogar** y solo ve el **Presupuesto Hogar**.
_Evitar_: usuario, familiar, nombres o parentescos concretos

### Presupuestos y cuentas

**Presupuesto**:
Un archivo de presupuesto de Actual, con sus propias **Cuentas** y categorías.
_Evitar_: budget, libro

**Presupuesto Personal**:
El **Presupuesto** de las finanzas propias del **Administrador**.

**Presupuesto Hogar**:
El **Presupuesto** de los gastos compartidos del **Hogar**; el único que la **Capa Hogar** expone.

**Cuenta**:
Un contenedor de dinero dentro de un **Presupuesto**: cuenta bancaria, tarjeta de crédito, crédito o inversión.
_Evitar_: "cuenta" para referirse a una **Cuenta fija**

**Cuenta fija**:
Obligación periódica del **Hogar** (luz, agua, arriendo) con fecha de vencimiento y un responsable de pagarla. Siempre se escribe con el adjetivo.
_Evitar_: cuenta por pagar, boleta, "cuenta" a secas

### Importación

**Emisor**:
Institución que entrega una **Cartola**, sea banco o fintech.
_Evitar_: banco (no todos lo son)

**Cartola**:
Archivo de movimientos de una **Cuenta** que entrega un **Emisor** (`.xls`, CSV o PDF).
_Evitar_: estado de cuenta, extracto

### Software

**Capa Hogar**:
El software propio que da a los **Miembros del hogar** acceso al **Presupuesto Hogar**: un backend y una PWA.
_Evitar_: "Hogar" a secas, app
