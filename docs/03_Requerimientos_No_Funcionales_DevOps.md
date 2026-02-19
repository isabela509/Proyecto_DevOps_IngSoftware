## 3.3 Seguridad Transaccional

* **RNF-PAY-SEC-01 (Tokenización):** Los datos sensibles de tarjetas no deben almacenarse en el sistema; deben manejarse mediante tokenización proporcionada por Stripe.
* **RNF-PAY-SEC-02 (Cumplimiento PCI-DSS):** El sistema debe cumplir con estándares básicos de seguridad PCI-DSS para procesamiento de pagos.
* **RNF-PAY-SEC-03 (Protección contra fraude):** El sistema debe validar transacciones sospechosas mediante mecanismos antifraude proporcionados por la pasarela de pagos.

---

## 3.4 Disponibilidad y Rendimiento

* **RNF-PAY-OPS-01 (Tiempo de respuesta):** El procesamiento del pago no debe exceder los 5 segundos en condiciones normales.
* **RNF-PAY-OPS-02 (Tolerancia a fallos):** En caso de fallo en la pasarela de pago, el sistema debe registrar el evento y permitir reintentar la transacción.
* **RNF-PAY-OPS-03 (Logging estructurado):** Todas las transacciones deben generar logs en formato JSON incluyendo `transaction_id`, `user_id`, `amount` y `status`.