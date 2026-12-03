# Módulos OCA para el Producto 5 (Odoo 17 Community)

Copiados de los repositorios de la OCA, rama 17.0 (descargados el 03/12/2026).
Se montan en Odoo como `/mnt/oca-addons` (ver `docker-compose.yml` y `config/odoo.conf`).

| Módulo | Repositorio OCA | Para qué |
| --- | --- | --- |
| account_financial_report | account-financial-reporting | Libro mayor, libro diario, sumas y saldos |
| account_tax_balance | account-financial-reporting | Dependencia de l10n_es_aeat |
| account_fiscal_year | account-financial-tools | Años fiscales |
| account_fiscal_month | account-financial-tools | Periodos mensuales |
| account_lock_date_update | account-financial-tools | Cerrar y reabrir periodos (fechas de bloqueo) |
| l10n_es_aeat | l10n-spain | Base de las declaraciones AEAT |
| l10n_es_aeat_mod303 | l10n-spain | Modelo 303 (IVA) |
| l10n_es_vat_book | l10n-spain | Libros del IVA |
| report_xlsx | reporting-engine | Dependencia (informes en Excel) |
| date_range | server-ux | Dependencia (rangos de fechas) |

Instalación probada en una base de datos nueva con país España: sin errores.
