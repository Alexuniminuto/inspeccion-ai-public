# Inspeccion-AI (Public Overview)

Plataforma y flujo de apoyo para la evaluación ergonómica ocupacional bajo metodologías **REBA**, **ROSA** y **DUAL** (enfoque integrado para puestos con exigencias combinadas de postura/carga y entorno de oficina), orientado a la estructuración documental y generación de informes técnicos.

> **Nota de alcance:** Este repositorio corresponde a la vitrina pública de divulgación, arquitectura conceptual y metodología. La operación privada, configuraciones de infraestructura y activos sensibles se mantienen separados del repositorio principal.

## Problema abordado
Las evaluaciones ergonómicas en entornos laborales suelen requerir cruzar observaciones posturales, condiciones del puesto y criterios normativos en formatos consistentes y trazables. **Inspeccion-AI** busca estandarizar el levantamiento de criterios, la integración metodológica y la estructura de salida documental para agilizar la revisión técnica sin perder el criterio del evaluador.

## Metodologías soportadas
- **REBA:** Evaluación postural y de carga biomecánica para segmentos corporales y exigencias físicas.
- **ROSA:** Evaluación de puestos de trabajo en oficina y uso de equipos/periféricos (referenciada bajo **NTP 1173 INSST 2022** y normativas complementarias como **ISO 11228** y **GTC 256:2021**).
- **DUAL:** Enfoque de integración para roles con coexistencia de actividades operativas/posturales y componentes de oficina, evitando la suma directa de puntuaciones metodológicamente heterogéneas y priorizando según prevalencia funcional y contexto.

## Tecnologías y enfoque técnico
- **Frontend / Interfaz:** Formulario web unificado para captura estructurada de variables y evidencias.
- **Backend y generación documental:** Servicios web y motor de generación de reportes en PDF.
- **Nube y despliegue:** Alojamiento en servicios gestionados en la nube con separación entre entorno operativo y documentación pública.
- **Asistencia de IA:** Apoyo en estructuración y redacción técnica asistida, sujeto a validación profesional del evaluador.

## Estado actual
- **Implementación 4.0:** Completada.
- **Implementación 5.0:** Gobernanza y continuidad completadas.
- **Implementación 6.0:** En consolidación operativa y ajuste de consistencia documental.

## Roadmap (próximos hitos)
- **Formulario Unificado v1:** Refinamiento de campos, validaciones y alineación con evidencias.
- **Homologación ligera ROSA:** Mayor coherencia entre variables capturadas, puntuaciones y salidas de reporte.
- **Release Candidate:** Consolidación de estabilidad funcional y documentación técnica de referencia.

## Documentación del proyecto
- `docs/introduccion.md` — Origen, necesidad y objetivo general.
- `docs/arquitectura-general.md` — Flujo conceptual del sistema.
- `docs/reba.md` — Alcance y aplicación de REBA.
- `docs/rosa.md` — Metodología asistida y criterios ROSA.
- `docs/dual.md` — Integración metodológica DUAL.
- `docs/roadmap.md` — Evolución de versiones e hitos.
- `docs/autor-y-aprendizajes.md` — Perfil, aprendizajes y enfoque aplicado.
