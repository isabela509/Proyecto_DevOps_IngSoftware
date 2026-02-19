## Módulo de Pagos

### RF-PAY-01: Procesar pago con tarjeta
**Como** cliente autenticado  
**Quiero** pagar mi pedido utilizando tarjeta de crédito o débito  
**Para** completar la compra de manera segura.  

**Criterios de Aceptación:**
- [ ] El sistema debe validar que el usuario esté autenticado antes de procesar el pago.
- [ ] El sistema debe integrarse con la pasarela de pagos Stripe.
- [ ] Si el pago es exitoso, el estado del pedido debe cambiar a "Pagado".
- [ ] Si el pago falla, debe mostrarse un mensaje claro al usuario.
- [ ] Se debe generar un identificador único de transacción (`transaction_id`).

---

### RF-PAY-02: Visualizar historial de pagos
**Como** cliente autenticado  
**Quiero** ver el historial de mis pagos realizados  
**Para** tener control y seguimiento de mis transacciones.  

**Criterios de Aceptación:**
- [ ] El sistema debe mostrar fecha, monto y estado del pago.
- [ ] Solo deben mostrarse los pagos del usuario autenticado.
- [ ] El historial debe ordenarse por fecha descendente.

---

### RF-PAY-03: Confirmación de pago
**Como** cliente  
**Quiero** recibir una confirmación luego de realizar un pago  
**Para** asegurarme de que la transacción fue exitosa.  

**Criterios de Aceptación:**
- [ ] El sistema debe mostrar una pantalla de confirmación.
- [ ] Debe enviarse un correo electrónico con el detalle de la transacción.
- [ ] El correo debe incluir el `transaction_id`.