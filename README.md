# Compañero Seguro 🤝

> Un asistente personal cercano y atento diseñado específicamente para acompañar a personas mayores en su día a día, ofreciendo compañía conversacional y una conexión rápida y sencilla con sus familiares y servicios de emergencia.

## Descripción

**Compañero Seguro** es una aplicación pensada para mejorar la calidad de vida de las personas mayores, facilitando:
- 💬 Compañía conversacional y recuerdos compartidos
- 👨‍👩‍👧 Conexión con familiares cercanos
- 🚨 Acceso rápido a servicios de emergencia
- 💊 Recordatorios de medicación
- 🧠 Intercambio de sabiduría entre usuarios
- 📸 Álbum familiar compartido
- 🏃 Actividades diarias adaptadas

## Entidades del proyecto

### FamilyContact
Contactos familiares del usuario mayor.
- `name`, `relationship`, `phone`, `email`

### Memory
Recuerdos personales que el usuario puede guardar y compartir.
- `title`, `content`, `theme`, `audio_url`, `shared`

### WisdomExchange
Preguntas y respuestas entre usuarios — intercambio de sabiduría.
- `question`, `topic`, `asker_name`, `response_content`, `response_audio_url`, `responder_email`, `appreciation_count`, `status`

### DailyCheckin
Check-in diario de bienestar.
- `feeling`, `date`, `action_taken`

### CoffeeMoment
Momentos de conexión social entre usuarios.
- `status`, `interests`, `connected_with`, `last_active`

### MedicationReminder
Recordatorios de medicación configurados por familiares o el propio usuario.
- `senior_email`, `configured_by_email`, `medication_name`, `description`, `time`, `days`, `active`

### MedicationLog
Registro de toma de medicación.
- `senior_email`, `medication_id`, `medication_name`, `scheduled_time`, `confirmed_at`, `status`, `notes`

### FamilyAlbum
Fotos compartidas en el álbum familiar.
- `senior_email`, `uploader_email`, `photo_url`, `album_name`, `caption`, `photo_date`, `approved`

### DailyActivity
Actividades diarias disponibles en la app.
- `type`, `title`, `description`, `duration_minutes`, `difficulty`, `instructions`, `audio_url`, `active`

### UserActivityLog
Registro de actividades completadas por los usuarios.
- `user_email`, `activity_id`, `activity_type`, `completed_at`, `notes`, `streak_count`

### WellnessStatus
Estado de bienestar del usuario mayor (para alertar a familiares).
- `user_email`, `last_activity`, `status`, `last_notified`, `notification_sent`

### PlazaMessage
Mensajes en la plaza pública de la comunidad.
- `sender_email`, `sender_name`, `sender_avatar`, `message`, `timestamp`

### DailyNotification
Notificaciones diarias enviadas al usuario.
- `user_email`, `message`, `notification_type`, `sent_at`, `read`

### DailyNotificationPrefs
Preferencias de notificaciones diarias.
- `user_email`, `enabled`, `notification_time`, `notification_type`, `frequency`, `last_notification_date`

### RemoteSettings
Configuración remota del perfil del mayor (gestionada por familiares).
- `senior_email`, `font_size`, `emergency_contacts`, `voice_enabled`, `notification_frequency`

### PoemSubscription
Suscripción a poemas diarios.
- `trial_started_at`, `subscribed_at`, `status`

### InterestCircle
Círculos de interés por hobby o afición.
- `hobby`, `message`

### IdentityVerification
Verificación de identidad de usuarios.
- `user_email`, `verification_method`, `verification_date`, `status`, `rejection_reason`

### ContentReport
Reportes de contenido inapropiado.
- `user_email`, `content`, `violation_type`, `blocked_at`, `ai_confidence`

## Tecnología

- **Plataforma:** Base44
- **App ID:** `69ced12a0a3faad75bcb09e9`

## Estado del proyecto

🚧 En desarrollo activo

---

*Construido con ❤️ para acompañar a nuestros mayores*
