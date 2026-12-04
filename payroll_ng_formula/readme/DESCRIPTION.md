Integra el motor de fórmulas NG (librería Rust `ng_motor`) con OCA `payroll`.

Cada concepto de liquidación es una regla salarial (`hr.salary.rule`) con tipo de
importe y de condición **Fórmula NG**, que define fórmulas de _unidad_, _unitario_,
_importe_ y _condición_ escritas en el lenguaje del sistema de sueldos NG (`#10`,
`TABLA(...)`, `RECIBOS(...)`, `NOVEDADES(...)`, auxiliares con `?`, etc.).

El módulo es genérico (sin lógica argentina): aporta las tablas, las fórmulas
auxiliares, las novedades, los valores manuales por concepto y el registro de funciones
y variables que otros módulos (p. ej. `l10n_ar_payroll`) extienden.

Notas de la versión 19.0:

- Depende de `payroll_rule_tag`, que OCA todavía no migró a 19.0: el repositorio
  incluye un port de ese módulo.
- En 19.0 el contrato es un `hr.version`: `CONTRATO_FECHA_INICIO` y
  `CONTRATO_FECHA_FIN` son las fechas del contrato (`contract_date_start` y
  `contract_date_end`), no las de la versión vigente.
- La ayuda de las fórmulas NG se muestra en la pestaña **Ayuda NG** de la regla
  salarial, porque OCA `payroll` 19.0 no tiene la ayuda de fórmulas extensible de 18.0.
