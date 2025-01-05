Este reto consiste en crear una alerta en cloud watch que nofitique cada vez que el uso de cpu de una instancia en ec2 alcance el 70 % . 

![image](https://github.com/user-attachments/assets/940cd31c-2f5d-4a7d-a96f-23d94c9474b4)


---

##Creando una instancia en EC2 

1. Dentro de la terminar grafica del servicio EC2 vamos a intances > launch instances 
<img width="1426" alt="Captura de pantalla 2025-01-04 a la(s) 9 29 19 p m" src="https://github.com/user-attachments/assets/66766d7e-9254-4f13-a86a-f5f4a0b7d4d2" />
2.En la sección de configuracion le damos un nombre a la instancia, "mywebserver", elegimos el SO de la imagen que en este caos sera "linux" y finalizamos seleccionando el tipo de imagen que esté dentro del free tier. Para finalizar damos click en "Launch instance"
<img width="1407" alt="image" src="https://github.com/user-attachments/assets/23480d71-e684-418f-baf1-48f0018783d4" />
---
## Crando alerta en cloudwatch 

1. Vamos al servicio de cloudwatch, en el costado derecho encontraremos la opcion "Alarms"   y posterior a ello daremos click en crear alarma. 
<img width="1413" alt="image" src="https://github.com/user-attachments/assets/2272c4ad-63bd-486c-ab91-041110591cf2" />
2. Click en crear alarma
<img width="1434" alt="image" src="https://github.com/user-attachments/assets/8256c715-c9b1-4d2d-a700-ebee7dff96b0" />
3.Go to Metric → Select metric → EC2 → Per-Instance-Metrics → CPU Utilization → Select metric 
<img width="1322" alt="image" src="https://github.com/user-attachments/assets/37608118-6c2e-4266-bfa9-8552f77336e6" />
4.Dentro de este apartado nos encontramos configurando el trigger de la alarma que vendría siendo el 70% de utilizacion de la acapacidad de la CPU de la instancia EC2. 
<img width="1412" alt="image" src="https://github.com/user-attachments/assets/f14246c8-ac83-4e85-bd4b-610b2566232e" />
<img width="1001" alt="image" src="https://github.com/user-attachments/assets/eb262e64-b5c2-471f-9048-3019d2142f62" />
5. creamos un nuevo topico 
<img width="1003" alt="image" src="https://github.com/user-attachments/assets/9a6c71e2-f361-400d-923c-da36b0591656" />
6. Texto de la alarma 
<img width="1006" alt="image" src="https://github.com/user-attachments/assets/78453fb5-0df0-417e-8454-08ddeb8aedd4" />
7. Dar click en "create alarm" 
<img width="1154" alt="image" src="https://github.com/user-attachments/assets/4b96da29-5fc6-4646-bf86-1f4d7aababe6" />
8. Esta solución tambien podria ser utilizada usando terraform 

`#cloudwatch.tf
resource "aws_cloudwatch_metric_alarm" "cpu-utilization" {
  alarm_name                = "high-cpu-utilization-alarm"
  comparison_operator       = "GreaterThanOrEqualToThreshold"
  evaluation_periods        = "2"
  metric_name               = "CPUUtilization"
  namespace                 = "AWS/EC2"
  period                    = "120"
  statistic                 = "Average"
  threshold                 = "80"
  alarm_description         = "This metric monitors ec2 cpu utilization"
  alarm_actions             = [ "${aws_sns_topic.alarm.arn}" ]
dimensions {
    InstanceId = "${aws_instance.my_instance.id}"
  }
}`

