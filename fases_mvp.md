# MVP: Reservas por WhatsApp y Calendario - Fases de Implementación

## Fase 1: Definición Operativa
- Confirmar servicios a ofrecer
- Confirmar duración de cada servicio y profesionales involucrados
- Confirmar horarios habituales de trabajo
- Confirmar festivos y excepciones (locales, autonómicos, nacionales)
- Confirmar política de cancelación
- Confirmar límites de antelación (mínimo/máximo para reservar)
- **Resultado:** Reglas documentadas convertibles en datos y validaciones

## Fase 2: Infraestructura
- Crear cuenta de Supabase
- Crear proyecto PostgreSQL (región cercana a España)
- Crear proyecto en Vercel
- Conectar repositorio de GitHub
- Configurar variables de entorno secretas
- Crear entornos de desarrollo, preproducción y producción
- **Resultado:** Entorno seguro separado para desarrollo y datos reales

## Fase 3: Base de Datos
- Crear migraciones iniciales
- Crear tablas principales (según spec mvp.md):
  - `employees`, `clients`, `services`, `employee_services`
  - `schedules`, `schedule_exceptions`
  - `appointments`, `whatsapp_conversations`, `appointment_changes`
- Añadir índices para disponibilidad y búsquedas
- Añadir restricciones de integridad
- Crear datos ficticios de prueba
- Configurar reglas de acceso
- **Resultado:** Estructura inicial estable y probada

## Fase 4: Acceso y Permisos
- Crear autenticación (Supabase Auth u equivalente)
- Crear usuarios: dueño y empleado
- Implementar sesión
- Implementar reglas de acceso por rol:
  - `owner`: acceso completo
  - `employee`: acceso limitado a citas asignadas
- Probar acceso denegado entre empleados
- **Resultado:** Solo usuarios autorizados pueden consultar o modificar citas

## Fase 5: Servicios y Horarios
- Crear interfaz para gestionar servicios
- Crear relación empleado-servicio (qué servicios puede hacer cada profesional)
- Crear horario habitual por día de semana y empleado
- Crear excepciones y festivos
- Añadir datos iniciales con configuración real del negocio
- **Resultado:** El negocio puede configurar cuándo hay disponibilidad

## Fase 6: Clientes
- Crear búsqueda de clientes
- Crear cliente nuevo (desde WhatsApp o dashboard)
- Normalizar número de WhatsApp (formato internacional)
- Evitar duplicados por teléfono
- Añadir datos mínimos (nombre, teléfono, fecha creación)
- **Resultado:** Todos los canales referencian a la misma identidad de cliente

## Fase 7: Disponibilidad
- Crear cálculo de huecos disponibles
- Aplicar horario habitual por empleado
- Aplicar excepciones y festivos
- Excluir citas existentes (prevenir solapamientos)
- Aplicar duración de servicio y límites operativos
- Crear prueba de solapamientos (validación de integridad)
- **Resultado:** La disponibilidad es fiable antes de permitir reservas

## Fase 8: Calendario y Reserva Manual
- Integrar FullCalendar en el dashboard
- Añadir vista mensual, semanal y diaria
- Añadir vista lista opcional
- Mostrar horarios laborales definidos
- Mostrar citas confirmadas y pendientes con distinción visual
- Abrir modal al pulsar/día seleccionar intervalo en el calendario
- Buscar o crear cliente dentro del modal
- Crear, editar y cancelar citas desde el calendario
- Permitir arrastrar y reprogramar citas
- Mostrar estados visualmente (colores por estado)
- Registrar canal y usuario creador de cada cita
- **Resultado:** El dueño puede operar todas las citas desde el dashboard

## Fase 9: WhatsApp de Prueba
- Crear aplicación en Meta for Developers
- Configurar número de prueba de WhatsApp
- Crear webhook y configurar HTTPS
- Verificar token y firma de las solicitudes
- Enviar y recibir mensajes de prueba
- Crear conversaciones ficticias en la base de datos
- **Resultado:** WhatsApp puede crear y consultar citas en entorno seguro

## Fase 10: Conversación Automatizada
- Crear navegación por estados del flujo WhatsApp:
  - `booking_started` → `awaiting_service` → `awaiting_employee` → `awaiting_date` → `awaiting_slot` → `pending_confirmation` → `confirmed` / `cancelled` / `expired` / `requires_human`
- Mostrar servicios y empleados disponibles en cada paso
- Mostrar disponibilidad real en cada paso
- Crear cita confirmada al final del flujo
- Consultar citas futuras por WhatsApp
- Cancelar citas por WhatsApp
- Guardar conversación incompleta para reanudar luego
- Derivar solicitudes desconocidas a intervención humana
- **Resultado:** El cliente puede completar una reserva sin usar el dashboard

## Fase 11: Confirmaciones y Recordatorios
- Crear plantillas de confirmación de cita (formato texto para WhatsApp)
- Crear plantilla de recordatorio (24 horas antes)
- Crear plantilla de cancelación
- Enviar confirmación tras creación manual o por WhatsApp
- Programar recordatorio 24 horas antes de la cita
- Gestionar errores de envío (fallos de red, plantillas no aprobadas)
- Evitar envíos duplicados (idempotencia)
- **Resultado:** El cliente recibe información fiable y el negocio reduce faltas

## Fase 12: Pruebas
Escenarios mínimos a validar:
- Dos clientes reservan el mismo horario (prevención de solapamiento)
- Un empleado intenta ver otra agenda (rechazo de acceso)
- Cita creada manualmente desde el calendario
- Cita creada por WhatsApp (flujo completo)
- Cancelación desde ambos canales (WhatsApp y dashboard)
- Reprogramación desde ambos canales
- Webhook duplicado (idempotencia)
- Conversación incompleta reanudada
- Horario de verano e invierno (cambios de zona horaria)
- Festivo local (excepción de horario)
- Empleado inactivo (filtros de disponibilidad)
- Servicio eliminado o desactivado (validaciones)
- WhatsApp fuera de servicio (manejo de errores)
- Mensaje desconocido (derivación a humano)
- Doble envío del botón guardar (prevención)
- **Resultado:** Casos normales y críticos validados

## Fase 13: Privacidad y Lanzamiento
- Publicar aviso de privacidad
- Configurar conservación y eliminación de datos
- Configurar proceso de borrado de datos personales
- Crear copia de seguridad inicial
- Migrar al número real de WhatsApp (salar del modo prueba)
- Presentar plantillas finales aprobadas por Meta
- Realizar lanzamiento limitado (grupo de prueba pequeño)
- Monitorizar fallos y conversaciones en producción
- **Resultado:** Lanzamiento controlado con posibilidad de detectar problemas

## Fase 14: Entrega Técnica por Fases
El desarrollo se divide en incrementos pequeños (orden priorizado):
1. Base de datos y entorno
2. Servicios y horarios
3. Disponibilidad compartida
4. Calendario y reserva manual
5. Acceso y permisos
6. Cliente y conversaciones
7. WhatsApp de prueba
8. Confirmaciones y recordatorios
9. Seguridad y privacidad
10. Lanzamiento

**Cada fase debe tener una validación antes de pasar a la siguiente.**

## 17. Criterios de Aceptación del MVP
El MVP estará terminado cuando:
- El dueño pueda crear, editar y cancelar citas desde el calendario
- Un empleado solo vea su propia agenda si es su permiso
- Un cliente pueda reservar desde WhatsApp
- Un cliente pueda consultar sus próximas citas
- Un cliente pueda cancelar una cita elegible
- Dos canales no puedan crear citas simultáneamente en el mismo horario
- Las citas se muestren en la hora local correcta (Europe/Madrid)
- El cliente reciba una confirmación por WhatsApp
- Los recordatorios no se dupliquen
- Los fallos de WhatsApp se puedan diagnosticar
- Los datos personales tengan reglas de acceso y conservación

## 18. Fuera del MVP Inicial
Dejar para fases posteriores:
- Pagos por adelantado, depósitos o penalizaciones
- Facturas y recibos
- Inteligencia artificial para conversaciones abiertas
- Reconocimiento de voz o imágenes
- Varios locales o números de WhatsApp
- Lista de espera automática
- Sincronización con Google Calendar o Outlook
- Aplicación móvil
- Fidelización y campañas comerciales
- Datos médicos o expedientes sensibles
- Analítica avanzada

## 19. Principios de Ejecución
- Implementar flujo de un solo empleado antes de ampliar permisos
- Usar componentes y convenciones existentes en TailAdmin Pro
- No instalar dependencias hasta que estén justificadas
- Mantener separada la lógica de disponibilidad de la interfaz
- Validar permisos y disponibilidad en el servidor
- Añadir textos nuevos a todos los idiomas (es, en, ar, de)
- Probar con datos ficticios antes de usar datos reales
- Evitar automatizaciones complejas hasta que el MVP haya sido utilizado

## 20. Próximas Decisiones Necesarias (Antes de comenzar código)
1. Cuántos empleados tendrá el primer lanzamiento
2. Qué servicios ofrecerán
3. Duración de cada servicio
4. Horarios habituales
5. Horarios de empleados individuales
6. Políticas de cancelación
7. Tiempo mínimo y máximo de reserva
8. Si una cita queda confirmada automáticamente
9. Si el dueño aprobará ciertas reservas
10. Qué datos internos puede ver cada empleado
11. Qué mensajes e idiomas necesita WhatsApp
12. Qué dominio y marca utilizará la aplicación
13. Qué acciones requieren confirmación manual
14. Qué datos deben conservarse y durante cuánto tiempo