# Registro de riesgos
ER=P×I; tratamiento obligatorio ≥12.
|ID|Riesgo|P|I|ER|Nivel|Respuesta|Responsable|
|---|---|---|---|---|---|---|---|
| RT-01 | Fallos de carga de imágenes | 4 | 4 | 16 | Crítico | Comprimir imagen, reintento local | DEV-2/QA |
| RT-02 | Semáforo lento sin índices | 3 | 4 | 12 | Alto | Optimizar consultas e índices | DEV-1 |
| RT-03 | Precio cero por validación | 3 | 5 | 15 | Alto | Validar precio > 0 y probar | DEV-1 |
| RT-04 | Acceso no autorizado | 2 | 5 | 10 | Medio | RBAC y pruebas de permisos | DEV-1 |
| RG-01 | Demora al calibrar cotizador | 4 | 3 | 12 | Alto | Taller de validación | BA/PO |
| RG-02 | Subestimación de Kanban | 3 | 3 | 9 | Medio | Reestimar y ajustar backlog | PM |
| RG-03 | Aumento de alcance SUNAT | 4 | 4 | 16 | Crítico | Control de cambios y DoR | PM |
| RG-04 | Bloqueos por poca coordinación | 3 | 3 | 9 | Medio | Daily y registro de bloqueos | PM |
| RE-01 | Internet inestable en taller | 4 | 3 | 12 | Alto | Modo offline y reintentos | DEV-2/QA |
| RE-02 | Fotos de catálogo tardías | 2 | 2 | 4 | Bajo | Aceptar y monitorear | BA/PO |
| RE-03 | Corte eléctrico | 2 | 4 | 8 | Medio | Respaldo y recuperación | PM |
| RE-04 | Variación precio de melamina | 3 | 3 | 9 | Medio | Actualizar precios y validar | BA/PO |
Fuente: PDF §8. Responsables y acciones complementados.
