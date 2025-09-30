# 🚛 Sistema de Gestión de Transporte y Custodia

Un sistema integral de análisis y gestión para operaciones de transporte y servicios de custodia, desarrollado con Power BI y análisis de datos.

## 📋 Descripción del Proyecto

Este proyecto proporciona un dashboard completo para el monitoreo y análisis de:
- **Operaciones de flota vehicular** (camionetas y motocicletas)
- **Gestión de personal de seguridad** y supervisión
- **Auditorías de clientes** y cumplimiento de estándares
- **Análisis de costos** operativos y rendimiento

## 🗂️ Estructura del Proyecto

```
gestion transporte/
├── cuport.pbix                    # Dashboard principal Power BI
└── datos/
    ├── dim_clientes.csv           # Dimensión: Información de clientes
    ├── dim_guardias.csv           # Dimensión: Personal de seguridad y supervisores
    ├── dim_tiempo.csv             # Dimensión: Calendario y tiempo
    ├── dim_vehiculos.csv          # Dimensión: Flota vehicular
    ├── h_auditoria.csv            # Hechos: Auditorías de supervisión
    ├── h_novedades_rrhh.csv       # Hechos: Asistencia y novedades RRHH
    └── h_operaciones_flota.csv    # Hechos: Operaciones vehiculares
```

## 📊 Fuentes de Datos

### Dimensiones
- **`dim_clientes.csv`**: Catálogo de clientes con ubicaciones y tiempos estándar de supervisión
- **`dim_guardias.csv`**: Personal de seguridad asignado por cliente y estructura de supervisión
- **`dim_vehiculos.csv`**: Inventario de vehículos con especificaciones de consumo
- **`dim_tiempo.csv`**: Dimensión temporal para análisis histórico

### Tablas de Hechos
- **`h_operaciones_flota.csv`**: Registro diario de operaciones vehiculares
  - Kilometraje recorrido y consumo de combustible
  - Horas de custodia y desvíos de ruta
  - Control de mantenimientos
- **`h_auditoria.csv`**: Supervisiones realizadas a clientes
  - Tiempo real vs. estándar de permanencia
  - Estado de completitud de auditorías
- **`h_novedades_rrhh.csv`**: Control de asistencia del personal
  - Estado de asistencia y reemplazos
  - Gestión de nómina

## 🎯 Indicadores Clave (KPIs)

### Operaciones de Flota
- **Eficiencia de Combustible**: Consumo real vs. esperado por vehículo
- **Desvíos de Ruta**: Porcentaje de operaciones con desvíos
- **Control de Mantenimiento**: Alertas por kilometraje de servicio

### Gestión de Personal
- **Ausentismo**: Porcentaje de ausencias por período
- **Cobertura de Reemplazos**: Efectividad en la gestión de suplencias
- **Productividad por Supervisor**: Distribución y rendimiento del equipo

### Calidad de Servicio
- **Cumplimiento de Auditorías**: Porcentaje de auditorías completas
- **Tiempo de Supervisión**: Adherencia a estándares por cliente
- **Cobertura Geográfica**: Distribución de servicios por ubicación

## 🚀 Cómo Usar

### Requisitos
- Microsoft Power BI Desktop
- Acceso a los archivos CSV en la carpeta `datos/`

### Instalación
1. Clone o descargue el repositorio
2. Abra `cuport.pbix` en Power BI Desktop
3. Actualice las fuentes de datos si es necesario
4. Explore los dashboards y reportes disponibles

### Actualización de Datos
Los archivos CSV deben actualizarse regularmente con:
- Nuevos registros de operaciones diarias
- Cambios en el personal o flota vehicular
- Actualizaciones en la información de clientes

## 📈 Análisis Disponibles

### Dashboard Principal
- Vista ejecutiva con KPIs principales
- Tendencias temporales de operaciones
- Alertas y excepciones operativas

### Reportes Detallados
- **Análisis de Flota**: Rendimiento por vehículo y tipo
- **Gestión RRHH**: Control de asistencia y productividad
- **Auditoría de Clientes**: Cumplimiento y calidad de servicio
- **Análisis Financiero**: Costos operativos y eficiencia

## 🔧 Mantenimiento

### Tareas Periódicas
- [ ] Actualización semanal de datos operativos
- [ ] Revisión mensual de dimensiones (clientes, vehículos, personal)
- [ ] Validación trimestral de KPIs y métricas
- [ ] Backup de archivos y configuraciones

### Troubleshooting
- Verificar formato de fechas en archivos CSV (YYYY-MM-DD)
- Validar integridad referencial entre dimensiones y hechos
- Confirmar codificación UTF-8 para caracteres especiales
