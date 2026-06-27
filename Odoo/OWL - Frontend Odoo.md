# OWL — Frontend Odoo 17/18/19

> Odoo Web Library. Framework de componentes JavaScript de Odoo (obligatorio desde v14, ES modules en v18/19).
> Fuente: skills de [[ypf17]].

## Estructura de archivos

```
mi_modulo/static/src/
├── components/
│   └── mi_componente/
│       ├── mi_componente.js
│       ├── mi_componente.xml
│       └── mi_componente.scss
├── fields/
│   └── mi_campo/
│       ├── mi_campo.js
│       └── mi_campo.xml
└── views/
    └── mi_vista_custom/
        ├── mi_vista.js
        └── mi_vista.xml
```

## Componente base — Odoo 18/19 (ES modules)

```javascript
import { Component, useState, onMounted, onWillUnmount } from "@odoo/owl";
import { useService } from "@web/core/utils/hooks";
import { registry } from "@web/core/registry";

export class MiComponente extends Component {
    static template = "mi_modulo.MiComponente";

    static props = {
        titulo: { type: String },
        recordId: { type: Number, optional: true },
        onGuardar: { type: Function, optional: true },
        "*": true,  // acepta cualquier prop adicional
    };

    static defaultProps = {
        recordId: false,
    };

    static components = {};

    setup() {
        this.state = useState({ cargando: false, datos: [], contador: 0 });

        this.orm = useService("orm");
        this.notification = useService("notification");
        this.action = useService("action");
        this.dialog = useService("dialog");

        onMounted(() => { this._cargarDatos(); });
        onWillUnmount(() => { /* cleanup */ });
    }

    get totalFormateado() {
        return `$ ${this.state.contador.toFixed(2)}`;
    }

    async _cargarDatos() {
        this.state.cargando = true;
        try {
            this.state.datos = await this.orm.searchRead(
                "mi.modulo.modelo",
                [["state", "=", "confirmed"]],
                ["name", "partner_id", "amount_total"],
                { limit: 20 }
            );
        } finally {
            this.state.cargando = false;
        }
    }
}
```

> **Odoo 17 legacy**: `/** @odoo-module **/` + asignación estática. En 18/19 usar ES modules directamente.

## Template XML

```xml
<templates xml:space="preserve">
    <t t-name="mi_modulo.MiComponente">
        <div class="mi-componente">
            <h2 t-esc="props.titulo"/>

            <div t-if="state.cargando">Cargando...</div>
            <t t-else="">
                <ul>
                    <li t-foreach="state.datos" t-as="item" t-key="item.id">
                        <span t-esc="item.name"/>
                        <span t-att-class="item.state === 'done' ? 'text-success' : 'text-muted'"
                              t-esc="item.amount_total"/>
                    </li>
                </ul>
            </t>

            <p t-esc="totalFormateado"/>
            <button class="btn btn-primary" t-on-click="incrementar">+1</button>
            <button t-on-click="() => this.state.contador = 0">Reset</button>
        </div>
    </t>
</templates>
```

### Directivas QWeb esenciales

```xml
<t t-esc="valor"/>                           <!-- escapa HTML -->
<t t-out="valorHTML"/>                       <!-- renderiza HTML (riesgo XSS) -->
<div t-if="cond">...</div>
<div t-elif="cond2">...</div>
<div t-else="">...</div>
<t t-foreach="lista" t-as="item" t-key="item.id">
    <!-- item_index, item_first, item_last disponibles -->
</t>
<div t-att-class="claseVariable"/>
<div t-attf-class="base-class {{extra}}"/>
<input t-ref="nombreRef"/>
```

## Hooks de ciclo de vida

```javascript
setup() {
    // onWillStart — async, ANTES del primer render (ideal para fetch)
    onWillStart(async () => {
        this.state.datos = await this.orm.searchRead("mi.modelo", [], ["name"]);
    });

    // onMounted — DESPUÉS del primer render, DOM disponible
    onMounted(() => { this.inputRef.el?.focus(); });

    // onWillUpdateProps — ANTES de re-render por cambio de props
    onWillUpdateProps(async (newProps) => {
        if (newProps.recordId !== this.props.recordId) {
            await this._cargarPorId(newProps.recordId);
        }
    });

    // onPatched — DESPUÉS de cada re-render
    onPatched(() => { /* reinicializar plugins DOM */ });

    // onWillUnmount — antes de destruir (cleanup)
    onWillUnmount(() => { clearInterval(this.timer); });
}
```

## ORM desde frontend

```javascript
setup() {
    this.orm = useService("orm");
}

// searchRead
const registros = await this.orm.searchRead(
    "mi.modulo.modelo", [["state", "=", "confirmed"]],
    ["name", "partner_id"], { limit: 50, order: "date desc" }
);

// call — método Python
const resultado = await this.orm.call(
    "mi.modulo.modelo", "action_confirm",
    [[this.props.recordId]], {}
);

// create / write / unlink
const id = await this.orm.create("mi.modulo.modelo", [{ name: "Nuevo" }]);
await this.orm.write("mi.modulo.modelo", [1, 2], { state: "confirmed" });
await this.orm.unlink("mi.modulo.modelo", [3]);

// readGroup — agrupado
const grupos = await this.orm.readGroup(
    "mi.modulo.modelo", [["state", "!=", "cancel"]],
    ["amount_total:sum"], ["partner_id"]
);
```

## RPC a controladores HTTP

```javascript
// Odoo 18/19
import { rpc } from "@web/core/network/rpc";

const resultado = await rpc("/mi_modulo/mi_ruta", { parametro: "valor" });
```

```python
# Controlador Python
from odoo import http
class MiControlador(http.Controller):
    @http.route('/mi_modulo/mi_ruta', type='jsonrpc', auth='user')
    def mi_ruta(self, parametro, **kwargs):
        return {"resultado": "ok"}
```

## Notificaciones y diálogos

```javascript
// Toast notifications
this.notification.add("Guardado", { type: "success" });   // success | warning | danger | info
this.notification.add("Error", { type: "danger", sticky: true });

// Confirmación modal
const { ConfirmationDialog } = await import("@web/core/confirmation_dialog/confirmation_dialog");
const confirmado = await new Promise((resolve) => {
    this.dialog.add(ConfirmationDialog, {
        title: "¿Confirmar?",
        body: "Esta acción no se puede deshacer.",
        confirm: () => resolve(true),
        cancel: () => resolve(false),
    });
});

// Abrir wizard
this.action.doAction({
    type: "ir.actions.act_window",
    res_model: "mi.modulo.wizard",
    views: [[false, "form"]],
    target: "new",
    context: { active_id: this.props.recordId },
});

// Efecto rainbow man
this.effect.add({ type: "rainbow_man", message: "¡Listo!" });
```

## Campos personalizados (widgets)

```javascript
import { standardFieldProps } from "@web/views/fields/standard_field_props";

class MiCampoMoneda extends Component {
    static template = "mi_modulo.MiCampoMoneda";
    static props = {
        ...standardFieldProps,
        simbolo: { type: String, optional: true },
    };

    get valorFormateado() {
        const valor = this.props.record.data[this.props.name];
        return `${this.props.simbolo || "$"} ${(valor || 0).toFixed(2)}`;
    }

    onChange(ev) {
        this.props.record.update({
            [this.props.name]: parseFloat(ev.target.value) || 0,
        });
    }
}

// Registrar
registry.category("fields").add("mi_campo_moneda", {
    component: MiCampoMoneda,
    displayName: "Mi Campo Moneda",
    supportedTypes: ["float", "monetary"],
    extractProps: ({ attrs }) => ({ simbolo: attrs.simbolo }),
});
```

```xml
<!-- Uso en vista -->
<field name="amount_total" widget="mi_campo_moneda" simbolo="'€'"/>
```

## Extender vistas nativas

```javascript
// Extender ListController
import { listView } from "@web/views/list/list_view";
import { ListController } from "@web/views/list/list_controller";

class MiListController extends ListController {
    setup() {
        super.setup();
        this.notification = useService("notification");
    }

    async accionMasiva() {
        const ids = this.model.root.selection.map((r) => r.resId);
        await this.orm.call("mi.modulo.modelo", "accion_masiva", [ids]);
        await this.model.root.load();
        this.notification.add(`${ids.length} procesados`, { type: "success" });
    }
}

registry.category("views").add("mi_modulo_list", {
    ...listView,
    Controller: MiListController,
    buttonTemplate: "mi_modulo.MiListButtons",
});
```

```xml
<!-- En la vista XML: activar con js_class -->
<list js_class="mi_modulo_list">...</list>
```

## Traducción de strings

```javascript
import { _t } from "@web/core/l10n/translation";
const mensaje = _t("Operación exitosa");
// En XML no hace falta _t() — se traducen automáticamente
```

## useState — reglas de reactividad

```javascript
this.state = useState({ valor: 0, lista: [] });

this.state.valor = 5;           // ✅ reactivo
this.state.lista.push("item");  // ✅ reactivo (arrays son proxy)
// this.state = { valor: 5 };  // ❌ NO reactivo — pierde la referencia
```

## Declaración en `__manifest__.py`

```python
'assets': {
    'web.assets_backend': [
        'mi_modulo/static/src/components/mi_componente/mi_componente.js',
        'mi_modulo/static/src/components/mi_componente/mi_componente.xml',
        'mi_modulo/static/src/components/mi_componente/mi_componente.scss',
    ],
    'web.report_assets_common': [
        'mi_modulo/static/src/scss/mi_reporte.scss',
    ],
},
```

## Ver también

- [[Desarrollo - ORM y Modelos]]
- [[Desarrollo - Vistas XML]]
- [[Desarrollo - Manifest]]
- [[Odoo 17 - Referencia]]
- [[Odoo 19 - Referencia]]
