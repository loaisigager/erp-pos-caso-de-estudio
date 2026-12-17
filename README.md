# ERP y punto de venta con IA: caso de estudio

[English version](README.en.md)

Sistema hecho a medida para una carnicería y distribuidora de carnes en Nicaragua, en uso diario: **facturación con impuestos locales, inventario por lotes FIFO con kardex valorizado, analítica de negocio y una capa de IA que responde preguntas en español con SQL de solo lectura.**

> **El código es privado**, porque es el sistema de un negocio en operación. Este repositorio documenta cómo está hecho, con videos y capturas del sistema real. Si quieres ver el código o un recorrido en vivo, escríbeme.

![Recorrido por el ERP](media/erp_recorrido.gif)

## Videos

### 1. Recorrido: panel, analítica, punto de venta, inventario y kardex · 46 s

<!-- ARRASTRA AQUÍ: videos/salida/01_erp_es.mp4 · cursor en la línea vacía de abajo -->


[Archivo del video](media/videos/erp_recorrido_es.mp4) · [English version](media/videos/erp_recorrido_en.mp4)

### 2. IA dentro del ERP: chat de SQL, tabla dinámica, copiloto y resumen ejecutivo · 1 min 55 s

<!-- ARRASTRA AQUÍ: videos/salida/04_erp_ia_es.mp4 · cursor en la línea vacía de abajo -->


[Archivo del video](media/videos/erp_ia_es.mp4) · [English version](media/videos/erp_ia_en.mp4)

### 3. La base de datos: modelo, decisiones de diseño y una consulta · 44 s

https://github.com/user-attachments/assets/e9548d8e-18b6-4b43-8718-f616206116d3

[Archivo del video](media/videos/base_de_datos_es.mp4) · [English version](media/videos/base_de_datos_en.mp4)

### 4. Una venta de punta a punta, validada en psql: lotes FIFO y kardex · 1 min 37 s

<!-- ARRASTRA AQUÍ: videos/salida/05_facturacion_es.mp4 · cursor en la línea vacía de abajo -->


[Archivo del video](media/videos/facturacion_es.mp4) · [English version](media/videos/facturacion_en.mp4)

### 5. Ingreso de mercadería con flete, validado en psql: costo por línea, lotes y kardex · 1 min 48 s

<!-- ARRASTRA AQUÍ: videos/salida/06_ingreso_compra_es.mp4 · cursor en la línea vacía de abajo -->


[Archivo del video](media/videos/ingreso_compra_es.mp4) · [English version](media/videos/ingreso_compra_en.mp4)

Los videos y las capturas muestran datos reales del negocio. Los nombres de los clientes están ocultos. La venta y la compra de los dos últimos videos se hicieron sobre una **copia** de la base, nunca sobre la de producción; la consola de psql muestra la salida real de las consultas.

## En cifras

| | |
|---|---|
| Código de la aplicación (`app/`) | ≈43.000 líneas de PHP |
| Pruebas automáticas (Pest) | ≈1.500 |
| Commits en 2026 | ≈340 |
| Base de datos | PostgreSQL, 37 tablas y vistas (3 materializadas) |
| Análisis estático | PHPStan / Larastan, nivel 5 |

**Stack:** PHP 8.4 · Laravel 13 · Livewire 4 · Alpine.js · Tailwind CSS · PostgreSQL 17 · Laravel Reverb (WebSocket) · colas de Laravel · Pest · entorno reproducible con Nix (devenv).

## Qué hace

- **Punto de venta:** facturación con IVA, ISC y retención de IR; contado o crédito; descuentos con motivo; recibo imprimible.
- **Compras:** recepción de mercadería por proveedor y bodega, con flete y otros gastos repartidos en el costo de cada línea.
- **Inventario:** lotes FIFO, existencias por proveedor y bodega, traslados, conteo físico, alertas de stock bajo, importación desde Excel y conversión de unidades (libra, paquete, unidad).
- **Kardex valorizado:** cada entrada, salida y ajuste con su saldo en unidades y en dinero.
- **Ventas que se anulan, no se borran:** queda registrado quién, cuándo y por qué, y la mercadería vuelve al stock o se da de baja.
- **Analítica:** panel de BI, explorador de reportes con tablas dinámicas y gráficos, exportación a Excel.
- **IA:**
  - chat que convierte preguntas en español en SQL;
  - copiloto de BI que responde con las cifras del período;
  - análisis del período que genera un informe ejecutivo.

## Arquitectura

La lógica de negocio vive en capas (un DDD liviano). Los componentes Livewire solo orquestan.

```mermaid
flowchart LR
    UI["Livewire + Alpine<br/>(pantallas)"] --> APP["Application<br/>servicios de caso de uso"]
    APP --> DOM["Domain<br/>Inventory · Invoice · Analytics<br/>reglas, value objects, eventos"]
    APP --> INF["Infrastructure<br/>repositorios Eloquent"]
    INF --> PG[("PostgreSQL")]
    DOM -. eventos .-> Q["Cola de trabajos"]
    Q --> MV["Vistas materializadas<br/>de analítica"]
    MV -. WebSocket (Reverb) .-> UI
```

### Del ingreso de mercadería a la venta

```mermaid
flowchart LR
    C["Recepción de compra<br/>(proveedor, factura, flete)"] --> L["Lote nuevo<br/>costo unitario final"]
    L --> K1["Kardex: entrada<br/>+ saldo"]
    V["Venta en el punto de venta"] --> F["Asignación FIFO<br/>lote más antiguo primero"]
    F --> K2["Kardex: salida<br/>+ saldo"]
    F --> D["detalle_venta<br/>con el lote usado"]
    A["Anulación"] --> R["Devuelve al stock<br/>o da de baja"]
    R --> K3["Kardex: ajuste"]
```

### Chat de SQL: cómo se protege

```mermaid
flowchart LR
    P["Pregunta en español"] --> G["Agente que genera SQL<br/>(esquema permitido en el prompt)"]
    G --> V{"Validador<br/>solo SELECT / WITH<br/>tablas permitidas"}
    V -- rechazada --> X["No se ejecuta"]
    V -- válida --> RO[("Rol de PostgreSQL<br/>de solo lectura")]
    RO --> S["Limpieza del resultado<br/>columnas sensibles fuera"]
    S --> R["Agente que redacta<br/>la respuesta"]
```

Lo que el chat puede leer se define en tres lugares que deben coincidir: la lista de tablas permitidas, las columnas ocultas al modelo y los `GRANT` del rol de solo lectura en PostgreSQL. Si alguno de los tres no lo permite, la consulta no pasa.

El proveedor de IA se elige con un patrón *strategy*: Groq, Gemini, OpenRouter, Ollama (modelos locales) y otros, sin tocar el resto del código.

## Decisiones técnicas

1. **Lotes FIFO con costo promedio ponderado.** Cada venta descuenta primero del lote más antiguo y guarda qué lote usó. Así el costo de lo vendido es el real, no un promedio inventado.
2. **Kardex con saldo en cada movimiento.** Guardar el saldo (unidades y valor) junto a cada entrada y salida permite auditar el inventario en cualquier fecha. Un comando de conciliación compara el kardex con los lotes y muestra las diferencias antes de corregir nada.
3. **Nada se borra.** Una venta anulada queda marcada y se excluye por defecto con un *global scope*, también en las vistas de analítica. Quien necesita verlas lo pide de forma explícita.
4. **La IA nunca corre al cargar una pantalla.** El análisis del período va a una cola de trabajos y queda en caché. El panel se actualiza solo cuando el resultado está listo. Así una pantalla no tarda ni gasta tokens por abrirla.
5. **Métricas de código por capa, descontando el framework.** PHPMetrics cuenta a Laravel como acoplamiento propio. Un script separa ese ruido para que las alertas apunten a problemas reales, no al uso normal del framework.

## Calidad

- ≈1.500 pruebas con Pest (SQLite en las pruebas, PostgreSQL en producción).
- **Pruebas de mutación** (`pest --mutate`) en el dominio de inventario, para confirmar que las pruebas detectan errores de verdad.
- PHPStan con Larastan, nivel 5.
- Reporte de salud del código: complejidad cruzada con cobertura de pruebas, por carpeta. Indica qué conviene revisar primero.

## Capturas

| | |
|---|---|
| ![Panel de control](media/capturas/panel.png) Panel de control | ![Analítica](media/capturas/analitica.png) BI Analytics |
| ![Punto de venta](media/capturas/punto_de_venta.png) Punto de venta | ![Inventario](media/capturas/inventario.png) Inventario por lote |
| ![Kardex](media/capturas/kardex.png) Kardex valorizado | ![Chat de SQL](media/capturas/chat_sql.png) Chat de SQL con IA |
| ![Copiloto](media/capturas/copiloto.png) Copiloto BI | ![Informe ejecutivo](media/capturas/informe_ejecutivo.png) Informe ejecutivo |
| ![Modelo de datos](media/capturas/modelo_de_datos.png) Modelo de datos | ![Consulta SQL](media/capturas/consulta_sql.png) Consulta SQL |

## Lo que aprendí

- **La IA también detecta datos malos.** En las capturas, el informe marca un margen del 96 % como "inverosímil para el rubro": faltan costos de compra cargados. Validar lo que dice el modelo contra reglas del negocio es tan importante como la respuesta.
- **El modelo de datos manda.** Los lotes y el kardex costaron más al principio, pero hicieron posible el costo real por venta, las anulaciones limpias y la analítica.
- **Seguridad en capas para el SQL generado.** El validador, el rol de solo lectura y la lista de tablas se cubren entre sí: si uno falla, los otros siguen protegiendo.

---

**German Ernesto Loáisiga Medina** · Desarrollo web, bases de datos, IA y automatización · Managua, Nicaragua · [github.com/loaisigager](https://github.com/loaisigager)



https://github.com/user-attachments/assets/0a3a0aae-525f-428f-ad11-04df5a99b11b



https://github.com/user-attachments/assets/0186b908-59c5-46de-872f-691700970ac9



https://github.com/user-attachments/assets/c59d63e5-3d91-4bef-ac11-16019faa26be



https://github.com/user-attachments/assets/9c9616cb-07f0-4ae0-a854-12355f36f20a



https://github.com/user-attachments/assets/af776306-d94b-48cb-9287-343772f2ea02



https://github.com/user-attachments/assets/435f1a3a-a5b6-47cf-9fae-0692ff333d16



https://github.com/user-attachments/assets/d4f8e15c-aaab-4245-9f91-19a830125a21



https://github.com/user-attachments/assets/71326946-10bf-42db-84cd-d354cc571934



https://github.com/user-attachments/assets/4d4984d5-81ef-492c-bd6f-8236d4d3e6d1



https://github.com/user-attachments/assets/4b33fade-ecec-4561-ab2a-a3d01e632b17



https://github.com/user-attachments/assets/dc5329d3-dc52-407c-9e04-d471bc98d9f8



https://github.com/user-attachments/assets/98c68d7d-12e3-4588-991d-09417b2d61f5



https://github.com/user-attachments/assets/7aad08b1-82e4-4d3e-aa58-c286aa578064



https://github.com/user-attachments/assets/98e0814c-acfd-4e84-a802-ab58803224c5



https://github.com/user-attachments/assets/63090e9f-7fc6-4789-8782-b3a06c870e16



https://github.com/user-attachments/assets/d3564feb-c1d2-4220-a01a-839d665c7d1a



