En el día 2 se abarcara el uso de SNS  y el cómo funciona ? 

CloudWatch, en combinación con SNS, crea una solución de monitoreo completa que notifica al administrador en caso de cualquier problema en el entorno (alto uso de CPU, tiempo de inactividad, etc.).

![image](https://github.com/user-attachments/assets/d36d3d04-3c87-489d-a86a-46bd687e5f1c)

### SNS tiene tres componentes principales

**Publicador**  
La entidad que activa el envío de un mensaje (por ejemplo: Alarma de CloudWatch, cualquier aplicación o eventos de S3).

**Tema**  
Objeto al que publicas tu mensaje (≤256 KB). Los suscriptores se suscriben al tema para recibir el mensaje.  
Límite suave de 10 millones de suscriptores.

**Suscriptor**  
Un punto de conexión al que se envía el mensaje. Los mensajes se envían simultáneamente a los suscriptores.

