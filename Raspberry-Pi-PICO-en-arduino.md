Welcome to the Raspberry_pico wiki!

# Empecemos por lo mas sencillo.

> Raspberry_pico sobre Arduino IDE

* Agregamos en el gestor de tarjetas (Actualizado de ser posible)
  Cargar los dos paquetes.

    Arduino Mbed OS board y Arduino Mbed OS RP2040 Boards

* Después Hacer clic en -> Herramientas -> Placas -> Arduino Mbed OS RP2040 Boards -> Raspberry Pi Pico
* Presionar el botón y conectar la tarjeta Pico al ordenador (usar cables USB de buena calidad)
     La ordenador reconoceré al Rp_PICO como una unidad flash (memoria USB)
     El IDE debería reconocer el dispositivo conectado.
* Abrir el Sketch (archivo INO) que deseas compilar y cargar.
     Al hacer clic en la flecha de subir, el compilador tardará unos cuantos segundos antes de comunicarse con el Rsp_pico.
     Al terminar el Rsp_pico se abra reiniciado y dependiento del Sketch cargado podía activar un puerto COM distinto al inicial.

Nota:
Si el dispositivo actúa según lo planeado
{
 te felicito ya tienes a este monstruo dominado.
 }
else{
No te preocupes y repite los pasos.
Revisa que no tengas ninguna fuente o voltaje interfiriendo el proceso.
}

Recomendación: Si es tu primera vez busca en -> Archivos -> Ejemplos -> Basic -> Blink y carga este skecth 


