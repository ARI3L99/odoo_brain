# Widgets de Campos Custom (OWL)

> Referencia para crear field widgets propios en Odoo 17/18 con OWL. Un widget de campo es distinto a un componente OWL genérico: vive dentro de una vista (form, list, kanban) y está atado a un campo del modelo. Ver [[Odoo/OWL - Frontend Odoo|OWL — Frontend Odoo]] para componentes genéricos.

---

## 1. Conceptos base

### Componente OWL genérico vs. field widget

| | Componente OWL | Field widget |
|---|---|---|
| Propósito | UI arbitraria | Editar/mostrar un campo del modelo |
| Props | Definidas por el dev | `standardFieldProps` + extras opcionales |
| Registro | `registry.category("components")` | `registry.category("fields")` |
| Activación | Instanciado explícitamente | `<field name="x" widget="mi_widget"/>` |
| Valor | Manual | `props.record.data[props.name]` |
| Actualizar | Manual | `props.record.update({ [props.name]: valor })` |

### Registry de campos

```javascript
import { registry } from "@web/core/registry";

// Registrar
registry.category("fields").add("mi_widget", {
    component: MiWidgetComponent,
    displayName: "Mi Widget",
    supportedTypes: ["char", "text"],   // tipos de campo compatibles
    extractProps: ({ attrs, options }) => ({ ... }),  // opcional
});

// Usar en vista
// <field name="descripcion" widget="mi_widget" mi_opcion="valor"/>
```

### Cuándo usar cada tipo nativo

| Widget nativo | Tipo de campo | Cuándo usarlo |
|---|---|---|
| `char` | `Char` | Texto corto (default) |
| `text` | `Text` | Texto largo multilinea |
| `float` | `Float` | Número decimal |
| `integer` | `Integer` | Número entero |
| `monetary` | `Monetary` | Importe con moneda |
| `many2one` | `Many2one` | Relación a un registro |
| `many2many_tags` | `Many2many` | Tags visuales |
| `selection` | `Selection` | Dropdown de selección |
| `boolean` | `Boolean` | Checkbox |
| `date` | `Date` | Fecha |
| `datetime` | `Datetime` | Fecha y hora |
| `binary` | `Binary` | Archivos adjuntos |
| `image` | `Binary` | Imagen |

### `supportedTypes`

Declara qué tipos de campos de Odoo acepta el widget. Si no coincide con el tipo del campo en el modelo, Odoo lanza un error en dev mode.

```javascript
supportedTypes: ["float", "monetary"],   // acepta ambos
supportedTypes: ["char"],                // solo char
```

---

## 2. Estructura mínima de un field widget

### JS

```javascript
/** @odoo-module **/

import { Component } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { standardFieldProps } from "@web/views/fields/standard_field_props";

export class MiWidget extends Component {
    static template = "mi_modulo.MiWidget";

    static props = {
        ...standardFieldProps,
        // props adicionales opcionales declaradas en extractProps
        prefijo: { type: String, optional: true },
    };

    get valor() {
        return this.props.record.data[this.props.name];
    }

    onChange(ev) {
        this.props.record.update({ [this.props.name]: ev.target.value });
    }
}

export const miWidget = {
    component: MiWidget,
    displayName: "Mi Widget",
    supportedTypes: ["char"],

    // Mapea atributos XML y options a props del componente
    extractProps: ({ attrs, options }) => ({
        prefijo: attrs.prefijo || options.prefijo || "",
    }),
};

registry.category("fields").add("mi_widget", miWidget);
```

### XML (template)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="mi_modulo.MiWidget">
        <!-- Modo readonly -->
        <span t-if="props.readonly" class="o_field_widget">
            <t t-esc="props.prefijo"/> <t t-esc="valor"/>
        </span>
        <!-- Modo edicion -->
        <input t-else=""
               class="o_input"
               t-att-value="valor"
               t-on-change="onChange"/>
    </t>
</templates>
```

### Declarar en vista XML

```xml
<!-- Sin opciones -->
<field name="codigo" widget="mi_widget"/>

<!-- Con atributos custom -->
<field name="codigo" widget="mi_widget" prefijo="'COD-'"/>

<!-- Con options (dict Python-like) -->
<field name="codigo" widget="mi_widget" options="{'prefijo': 'COD-'}"/>
```

---

## 3. Props estándar de los field widgets

Definidas en `@web/views/fields/standard_field_props`:

```javascript
export const standardFieldProps = {
    id: { type: String, optional: true },      // id HTML del input (accesibilidad)
    name: { type: String },                     // nombre del campo en el modelo
    readonly: { type: Boolean, optional: true },// si el campo es solo lectura
    record: { type: Object },                   // el record completo
};
```

### Acceder al valor y otros campos

```javascript
// Valor del campo que maneja el widget
const valor = this.props.record.data[this.props.name];

// Otros campos del mismo record
const nombre = this.props.record.data["name"];
const partnerId = this.props.record.data["partner_id"];  // [id, display_name] para m2o

// Metadata del campo (definicion del modelo)
const campoMeta = this.props.record.fields[this.props.name];
// campoMeta.type, campoMeta.string, campoMeta.relation, campoMeta.digits, etc.

// Actualizar el campo
this.props.record.update({ [this.props.name]: nuevoValor });

// Actualizar y guardar inmediatamente (kanban)
this.props.record.update({ [this.props.name]: nuevoValor }, { save: true });
```

### `extractProps` — mapeo XML a props

```javascript
// en el objeto de registro:
extractProps: ({ attrs, options, context, string, viewType }, dynamicInfo) => ({
    // attrs: atributos del elemento <field> en el XML
    placeholder: attrs.placeholder,
    // options: contenido del atributo options="{...}"
    maxLineas: options.max_lines || 3,
    // dynamicInfo: info dinámica del form (domain, readonly, required)
    dominio: dynamicInfo.domain,
});
```

---

## 4. Field widgets por tipo de campo

### `char` / `text` — texto

```javascript
import { CharField } from "@web/views/fields/char/char_field";
import { useInputField } from "@web/views/fields/input_field_hook";
import { formatChar } from "@web/views/fields/formatters";

export class MiCharWidget extends Component {
    static template = "mi_modulo.MiCharWidget";
    static props = { ...standardFieldProps };

    setup() {
        // useInputField maneja el ciclo input → blur → update automaticamente
        useInputField({
            getValue: () => this.props.record.data[this.props.name] || "",
            parse: (v) => v.trim(),
        });
    }
}

registry.category("fields").add("mi_char", {
    component: MiCharWidget,
    supportedTypes: ["char", "text"],
});
```

### `float` / `integer` — numéricos

```javascript
import { formatFloat, formatInteger } from "@web/views/fields/formatters";
import { parseFloat, parseInteger } from "@web/views/fields/parsers";
import { useInputField } from "@web/views/fields/input_field_hook";
import { useNumpadDecimal } from "@web/views/fields/numpad_decimal_hook";

setup() {
    useInputField({
        getValue: () => formatFloat(this.props.record.data[this.props.name], { digits: [16, 2] }),
        refName: "numpadDecimal",
        parse: (v) => parseFloat(v),
    });
    useNumpadDecimal(); // soporte teclado numerico
}

// Obtener digits del campo
get digits() {
    return this.props.record.fields[this.props.name].digits || [16, 2];
}

// supportedTypes: ["float"]  o  ["integer"]
```

### `many2one` — relacional

El valor de un campo many2one en `record.data` es siempre `[id, display_name]` o `false`.

```javascript
get resId() {
    const val = this.props.record.data[this.props.name];
    return val ? val[0] : false;
}

get displayName() {
    const val = this.props.record.data[this.props.name];
    return val ? val[1] : "";
}

// Para actualizar un many2one:
this.props.record.update({ [this.props.name]: [nuevoId, nuevoNombre] });
// O para limpiar:
this.props.record.update({ [this.props.name]: false });
```

### `selection` — dropdown

```javascript
get opciones() {
    // Viene de la definicion del modelo: [[key, string], ...]
    return this.props.record.fields[this.props.name].selection;
}

onChange(ev) {
    const valor = JSON.parse(ev.target.value);  // ojo: puede ser false, int o string
    this.props.record.update({ [this.props.name]: valor });
}
```

### `boolean` — checkbox

```javascript
import { CheckBox } from "@web/core/checkbox/checkbox";
import { useRecordObserver } from "@web/model/relational_model/utils";

setup() {
    this.state = useState({});
    useRecordObserver((record) => {
        this.state.value = record.data[this.props.name];
    });
}

onChange(nuevoValor) {
    this.state.value = nuevoValor;
    this.props.record.update({ [this.props.name]: nuevoValor });
}
// supportedTypes: ["boolean"]
```

### `binary` / imagen

```javascript
// El valor de un campo binary es una string base64 o un bin_size (ej: "512 Bytes")
import { isBinarySize } from "@web/core/utils/binary";

get esUrl() {
    return isBinarySize(this.props.record.data[this.props.name]);
}
// supportedTypes: ["binary"]
```

---

## 5. Patch de widget existente

El patrón más habitual: extender comportamiento de un widget nativo sin reemplazarlo.

```javascript
/** @odoo-module **/

import { patch } from "@web/core/utils/patch";
import { CharField } from "@web/views/fields/char/char_field";

patch(CharField.prototype, {
    setup() {
        super.setup(...arguments);
        // agregar hooks, state, etc.
    },

    get formattedValue() {
        const val = super.formattedValue;
        return val ? val.toUpperCase() : val;
    },
});

// Para agregar props al componente:
patch(CharField.props, {
    miPropExtra: { type: String, optional: true },
});
```

También se puede patchear el objeto de registro (para cambiar `extractProps` o `supportedTypes`):

```javascript
import { charField } from "@web/views/fields/char/char_field";

patch(charField, {
    extractProps(info, dynamicInfo) {
        const props = super.extractProps(...arguments);
        props.miPropExtra = info.attrs.mi_attr;
        return props;
    },
});
```

### Ejemplo real: `web_field_tooltip` (ypf17)

Agrega un tooltip al label del campo usando `options="{'tooltip': 'Texto'}"` en el XML.

```javascript
// field_tooltip_patch.js
import { patch } from "@web/core/utils/patch";
import { FormLabel } from "@web/views/form/form_label";
import { usePopover } from "@web/core/popover/popover_hook";
import { FieldTooltipPopover } from "./components/field_tooltip_popover";

patch(FormLabel.prototype, {
    setup() {
        super.setup(...arguments);
        this._closeTimer = null;
        this._tooltipPopover = usePopover(FieldTooltipPopover, {
            position: "top-start",
            closeOnClickAway: true,
        });
    },

    get tooltipMessage() {
        return this.props.fieldInfo.options?.tooltip || null;
    },

    onLabelMouseEnter(ev) {
        if (!this.tooltipMessage) return;
        clearTimeout(this._closeTimer);
        this._tooltipPopover.open(ev.currentTarget, this._popoverProps());
    },

    onLabelMouseLeave() {
        if (!this.tooltipMessage) return;
        this._scheduleClose();
    },

    _popoverProps() {
        return {
            message: this.tooltipMessage,
            onPopoverMouseEnter: () => clearTimeout(this._closeTimer),
            onPopoverMouseLeave: () => this._scheduleClose(),
        };
    },

    _scheduleClose() {
        clearTimeout(this._closeTimer);
        this._closeTimer = setTimeout(() => this._tooltipPopover.close(), 250);
    },
});
```

```xml
<!-- field_tooltip_patch.xml — extiende el template nativo -->
<t t-name="web.FormLabel" t-inherit="web.FormLabel" t-inherit-mode="extension">
    <xpath expr="//label" position="attributes">
        <attribute name="t-on-mouseenter">onLabelMouseEnter</attribute>
        <attribute name="t-on-mouseleave">onLabelMouseLeave</attribute>
        <attribute name="t-on-click">onLabelClick</attribute>
    </xpath>
    <xpath expr="//label" position="inside">
        <t t-if="tooltipMessage">
            <i class="fa fa-info-circle o_field_tooltip_icon ms-1"/>
        </t>
    </xpath>
</t>
```

```xml
<!-- Uso en vista -->
<field name="mi_campo" options="{'tooltip': 'Este campo indica el código AFIP'}"/>
```

---

## 6. Formatters y Parsers

Importar desde `@web/views/fields/formatters` y `@web/views/fields/parsers`.

### Formatters principales

```javascript
import {
    formatChar,       // string → string (con soporte isPassword)
    formatFloat,      // number → string con separador decimal local
    formatInteger,    // number → string con separador de miles
    formatMany2one,   // [id, name] | false → string (el display_name)
    formatDate,       // luxon DateTime → string fecha localizada
    formatDateTime,   // luxon DateTime → string fecha+hora localizada
    formatMonetary,   // number → string con símbolo de moneda
    formatX2many,     // ids[] → "N registros"
} from "@web/views/fields/formatters";

// Uso
const texto = formatFloat(1234567.89, { digits: [16, 2] });
// → "1.234.567,89" (con locale AR)

const fecha = formatDate(luxonDate);
// → "27/06/2026" (con locale AR)

const m2o = formatMany2one([42, "Proveedor XYZ"]);
// → "Proveedor XYZ"
```

### Parsers principales

```javascript
import {
    parseFloat,    // string → number (respeta separador decimal local)
    parseInteger,  // string → number entero
    parseDate,     // string → luxon DateTime
    parseDateTime, // string → luxon DateTime
} from "@web/views/fields/parsers";

// parseFloat lanza UserError si el string no es un número válido
try {
    const num = parseFloat("1.234,56");  // → 1234.56
} catch (e) {
    // valor inválido
}
```

### Cuándo usarlos

- `formatX` en `get formattedValue()` para mostrar el valor en readonly
- `parseX` en `useInputField({ parse: ... })` para convertir el input del usuario
- `formatMany2one` para mostrar el nombre de un campo relacional sin el widget completo

---

## 7. Comunicación con el servidor desde un widget

```javascript
import { useService } from "@web/core/utils/hooks";
import { onWillStart, onWillUpdateProps, useState } from "@odoo/owl";

setup() {
    this.orm = useService("orm");
    this.state = useState({ opciones: [] });

    // onWillStart: carga inicial ANTES del primer render (bloquea render)
    onWillStart(async () => {
        await this._cargarOpciones(this.props.record.data["partner_id"]);
    });

    // onWillUpdateProps: cuando cambia el record o las props
    onWillUpdateProps(async (newProps) => {
        const newPartnerId = newProps.record.data["partner_id"];
        const oldPartnerId = this.props.record.data["partner_id"];
        if (newPartnerId?.[0] !== oldPartnerId?.[0]) {
            await this._cargarOpciones(newPartnerId);
        }
    });
}

async _cargarOpciones(partnerId) {
    if (!partnerId) {
        this.state.opciones = [];
        return;
    }
    try {
        this.state.opciones = await this.orm.searchRead(
            "mi.modelo",
            [["partner_id", "=", partnerId[0]]],
            ["name", "code"],
            { limit: 50 }
        );
    } catch (e) {
        // no relanzar — el widget debe degradar graciosamente
        this.state.opciones = [];
    }
}
```

### `onWillStart` vs `onMounted`

| Hook | Cuándo | Uso en widgets |
|---|---|---|
| `onWillStart` | Antes del primer render, async | Cargar datos necesarios para renderizar (preferido) |
| `onMounted` | Después del primer render, DOM disponible | Inicializar plugins DOM, focus |
| `onWillUpdateProps` | Antes de re-render por cambio de props | Recargar datos cuando cambia el record |

---

## 8. Widget editable vs. readonly

```javascript
// Desde las props
get esReadonly() {
    return this.props.readonly;
}
```

```xml
<t t-name="mi_modulo.MiWidget">
    <!-- Modo readonly: mostrar con span, sin interacción -->
    <span t-if="props.readonly" class="o_field_widget">
        <t t-esc="valorFormateado"/>
    </span>

    <!-- Modo edicion: mostrar input -->
    <div t-else="" class="o_field_widget">
        <input class="o_input"
               t-att-value="valorFormateado"
               t-on-change="onChange"
               t-att-placeholder="props.placeholder or ''"/>
    </div>
</t>
```

En vistas list la columna es readonly por defecto; se activa la edición con `editable="top"` o `editable="bottom"` en el atributo del `<list>`.

---

## 9. Ejemplo completo: Float con formato AR y badge de color

Widget para un campo `float` que muestra el valor en formato argentino (coma decimal) y agrega un badge de color según el rango.

### JS

```javascript
/** @odoo-module **/

import { Component, useState } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { standardFieldProps } from "@web/views/fields/standard_field_props";
import { formatFloat } from "@web/views/fields/formatters";
import { parseFloat } from "@web/views/fields/parsers";
import { useInputField } from "@web/views/fields/input_field_hook";
import { useNumpadDecimal } from "@web/views/fields/numpad_decimal_hook";
import { _t } from "@web/core/l10n/translation";

export class FloatBadgeField extends Component {
    static template = "mi_modulo.FloatBadgeField";
    static props = {
        ...standardFieldProps,
        digits: { type: Array, optional: true },
        umbrales: { type: Object, optional: true },  // { bajo: 100, alto: 1000 }
    };
    static defaultProps = {
        digits: [16, 2],
        umbrales: { bajo: 0, alto: 999999 },
    };

    setup() {
        this.state = useState({ hasFocus: false });

        useInputField({
            getValue: () => this.formattedValue,
            refName: "numpadDecimal",
            parse: (v) => parseFloat(v),
        });
        useNumpadDecimal();
    }

    get valor() {
        return this.props.record.data[this.props.name] || 0;
    }

    get formattedValue() {
        if (this.state.hasFocus) {
            return this.valor;
        }
        return formatFloat(this.valor, { digits: this.props.digits });
    }

    get badgeClass() {
        const { bajo, alto } = this.props.umbrales;
        if (this.valor < bajo) return "bg-danger";
        if (this.valor > alto) return "bg-success";
        return "bg-warning";
    }

    onFocusIn() { this.state.hasFocus = true; }
    onFocusOut() { this.state.hasFocus = false; }
}

export const floatBadgeField = {
    component: FloatBadgeField,
    displayName: _t("Float con Badge"),
    supportedTypes: ["float", "monetary"],
    extractProps: ({ attrs, options }) => ({
        digits: options.digits,
        umbrales: {
            bajo: options.bajo ?? 0,
            alto: options.alto ?? 999999,
        },
    }),
};

registry.category("fields").add("float_badge", floatBadgeField);
```

### XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="mi_modulo.FloatBadgeField">
        <!-- Modo readonly: valor + badge -->
        <div t-if="props.readonly" class="d-flex align-items-center gap-2">
            <span t-esc="formattedValue"/>
            <span t-att-class="'badge ' + badgeClass" t-esc="formattedValue"/>
        </div>

        <!-- Modo edicion: solo input -->
        <input t-else=""
               class="o_input text-end"
               type="text"
               t-ref="numpadDecimal"
               t-att-value="formattedValue"
               t-on-focus-in="onFocusIn"
               t-on-focus-out="onFocusOut"/>
    </t>
</templates>
```

### Uso en vista

```xml
<field name="amount_total"
       widget="float_badge"
       options="{'bajo': 500, 'alto': 10000, 'digits': [16, 2]}"/>
```

---

## 10. Declaración en manifest y assets

### Estructura convencional de carpetas

```
mi_modulo/
└── static/
    └── src/
        ├── fields/
        │   └── float_badge/
        │       ├── float_badge_field.js
        │       └── float_badge_field.xml
        └── components/
            └── mi_popover/
                ├── mi_popover.js
                └── mi_popover.xml
```

### `__manifest__.py`

```python
{
    "name": "Mi Modulo",
    "version": "17.0.1.0.0",
    "depends": ["web"],
    "assets": {
        "web.assets_backend": [
            # Orden: JS antes que XML cuando hay dependencias entre archivos
            "mi_modulo/static/src/fields/float_badge/float_badge_field.js",
            "mi_modulo/static/src/fields/float_badge/float_badge_field.xml",
        ],
    },
    "installable": True,
}
```

### Notas sobre assets

- El orden importa cuando un archivo importa de otro del mismo módulo (aunque en ES modules con `import` el orden es menos crítico que en legacy `require`)
- SCSS del widget: puede ir en el mismo grupo `web.assets_backend`
- No hace falta declarar archivos de `@web/...` — son del core y ya están cargados
- Para reportes: usar `web.report_assets_common` o `web.assets_print_layout`

---

## Ver también

- [[Odoo/OWL - Frontend Odoo|OWL — Frontend Odoo]]
- [[Odoo/Desarrollo - Vistas XML|Vistas XML]]
- [[Proyectos/ypf17|ypf17]] — tiene `web_field_tooltip` en `odoo/custom/src/otros/`
