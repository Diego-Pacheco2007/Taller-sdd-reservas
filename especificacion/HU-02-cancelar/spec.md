# HU-02 · Cancelar una reserva

Como estudiante quiero cancelar una reserva que hice previamente para liberar el laboratorio cuando no pueda asistir.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado que existe una reserva activa del estudiante y la solicitud se realiza con al menos [COMPLETAR: anticipación mínima], cuando el estudiante cancela su reserva, entonces el sistema elimina la reserva y [COMPLETAR: efecto en el laboratorio y en el límite de reservas del estudiante]. [NECESITA ACLARACIÓN: ¿con cuánta anticipación mínima se puede cancelar una reserva?] [NECESITA ACLARACIÓN: después de cancelar, ¿qué pasa con el laboratorio y con el límite de reservas del estudiante?]
- **CA-07 · Cancelación tardía.** Dado que existe una reserva activa del estudiante y falta menos de [COMPLETAR: anticipación mínima] para su hora de inicio, cuando el estudiante intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «[COMPLETAR: mensaje exacto de cancelación tardía]».
- **CA-08 · Reserva de otra persona.** Dado que existe una reserva registrada a nombre de otro estudiante, cuando un estudiante distinto intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «[COMPLETAR: mensaje exacto de reserva de otro estudiante]». [NECESITA ACLARACIÓN: ¿puede un estudiante cancelar la reserva de otro? ¿Qué mensaje se muestra?]
- **CA-09 · Reserva inexistente.** Dado que no existe ninguna reserva con el identificador indicado, cuando un estudiante intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «[COMPLETAR: mensaje exacto de reserva inexistente]».

## Fuera de alcance

- Modificar el horario o el laboratorio de una reserva existente (para cambiarla se debe cancelar y crear una nueva).
