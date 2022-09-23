# Ping

Ejecutar como administrador

## Qué es

Ping es una herramienta de diagnóstico para el símbolo del sistema de Windows. El programa de líneas de comandos sirve, en el marco del diagnóstico de red, para establecer si se puede acceder a otro ordenador conectado en una red local o red pública.

Ping se activa mediante las líneas de comando del mismo nombre, bien en combinación con la dirección IP o el nombre de host del ordenador de destino. Si el ordenador de destino no se encuentra en la misma red local que el ordenador de origen, se necesitan los datos del dominio.

## Como funciona

`ping 8.8.8.8`

* Sin otras opciones el programa envía cuatro paquetes de datos al ordenador de destino indicado y te ofrece información estadística sobre las solicitudes en el terminal.

    * **El ordenador de destino está accesible:** La información dada por el terminal incluye una tabla resumen que especifica el tiempo de respuesta respectivo, el tamaño del paquete y el TTL por paquete de respuesta. Además, obtienes información estadística sobe los paquetes enviados, recibidos y perdidos, además de información sobre la pérdida de paquetes en tanto por ciento, así como un análisis del tiempo de respuesta mínimo, máximo y de media.

    * **El ordenador de destino no está accesible:** En este caso recibirás la respuesta del terminal: “Ha terminado el tiempo de espera para esta solicitud”.

## Opciones del comando ping


Opción (selección) | Descripción
-- | --
-t | Con la opción -t se busca continuamente la conexión con el ordenador de destino seleccionado hasta que interrumpas el proceso con CTRL + C para poder ver la estadística Ping. Hablamos de un Ping infinito (ver Consejo más abajo).
-a <ip> | Utiliza el comando ping con la opción -a y la dirección IP del ordenador de destino para averiguar el nombre de host del destino. Se muestra el nombre del ordenador junto con la estadística Ping en el terminal.
-n <número> | Con la opción -n defines el número deseado de solicitudes de eco ICMP. Ping envía cuatro solicitudes en la configuración estándar.
-l <tamaño> | Con la opción -l defines el tamaño del paquete de solicitud de eco ICMP en bytes. El valor estándar es 32. Con ping pueden enviarse paquetes de datos con un tamaño máximo de 65 527 bytes.
-f | Si se ejecuta el comando ping con la opción -f, el programa pone el flag <Do not fragment> en la cabecera IP del paquete de solicitud de eco a 1. Una solicitud de este tipo no puede ser dividida en unidades menores por los nodos de red en su ruta al destino. Esta opción solo está disponible en redes IPv4.
-i <TTL> | Con la opción -i defines un TTL personal de usuario para tu solicitud eco ICMP. El máximo es 255.
-4 | La opción -4 obliga a la utilización de IPv4 y solo se utiliza si se dirige al receptor mediante el nombre del ordenador.
-6 | La opción -6 obliga a la utilización de IPv6 y solo se utiliza si se dirige al receptor mediante el nombre del ordenador.




ping www.google.com  