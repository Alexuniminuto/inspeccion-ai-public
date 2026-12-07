# Arquitectura General (Vista Conceptual)

## 1. Propósito del diseño
La arquitectura de **Inspeccion-AI** separa la captura estructurada de datos ergonómicos, la evaluación asistida por metodología y la generación documental en PDF, manteniendo un flujo trazable y modular.

En esta versión pública se presenta el esquema conceptual del sistema sin exponer configuraciones internas, credenciales ni detalles de infraestructura privada.

## 2. Flujo general del sistema

```text
[Usuario / Evaluador]
         │
         ▼
[Formulario Unificado]
  ├─ Variables REBA (postura / carga)
  ├─ Variables ROSA (oficina / equipos / periféricos)
  ├─ Contexto DUAL (campo + oficina)
  └─ Evidencia fotográfica del puesto
         │
         ▼
[Motor de Evaluación y Redacción Asistida]
  ├─ Reglas y criterios metodológicos (NTP 1173 / ISO / GTC)
  ├─ Síntesis de hallazgos y recomendaciones
  └─ Validación profesional del evaluador
         │
         ▼
[Generación de Informe PDF]
  └─ Documento pericial estructurado + evidencia fotográfica
