# Configura un router dedicado para que todo el tráfico a internet salga por tu servicio VPN

![](https://github.com/modoBitcoin/mikrotik/blob/main/router_vpn1.png)


En esta prueba vamos a configurar un router independiente en casa, en el que me garantice que solo el tráfico hacía internet salga por VPN.
 
Buscando hardware ethernet gigabit, con wireless y con actualizaciones constantes, experimentamos con un equipo MikroTik hAP ac2.

Hay muchos más dispositivos con RouterOS y también la posibilidad de virtualizar RouterOS en un equipo con varias interfaces de red. También puedes hacerlo con openWRT sin ningún problema, pero no en este modelo.

Sobre el servicio VPN compatible con Wireguard, decir que hay muchos, en este ejemplo vamos a hacerlo con Mullvad, hay muchos otros servicios que no he probado como iVPN, lnvpn.net que también son compatibles.

#Ventajas

-Red cableada e inalámbrica con salida a internet por VPN.

-Poder tener conectado varios dispositivos con la misma cuenta VPN.

-Bajo coste y consumo.

-Mejora el rendimiento y la estabilidad de la conexión VPN, evitas problemas con kill-switch, leaks en el tráfico a internet, etc.…...


Recuerda que este ejemplo es para tener un segundo router, pero hay muchas más opciones de configuración!



#Comenzando

Lo primero es acceder a la plataforma del servicio VPN Mullvad y descargamos los ficheros de configuración para wireguard. 
Ejemplo:

![](https://github.com/modoBitcoin/mikrotik/blob/main/wireguard_example_conf.png)

Descargamos el fichero de configuración de: https://github.com/modoBitcoin/mikrotik/blob/main/hap_ac2-wireguard.rsc

Abrimos el fichero con un editor de texto y configuramos las variables.
![](https://github.com/modoBitcoin/mikrotik/blob/main/variables.png)

Lo podemos guardar como 'configuration.rsc' para después cargarlo.

Accedemos por WinBox al router y actualizamos a la versión de RouterOS 7 si no está instalada.
Una vez dentro, restablecemos el equipo de fábrica sin ninguna configuración por defecto en System – Reset Configuration:

![](https://github.com/modoBitcoin/mikrotik/blob/main/reset.png)

Se reiniciará y arrancará el router sin ninguna configuración de fábrica.

Accedemos a Winbox, Files y subimos el archivo con el botón Upload.
Accedemos a TERMINAL de Winbox y escribimos el siguiente comando:

/import file=configuration.rsc

![](https://github.com/modoBitcoin/mikrotik/blob/main/importfile.png)

Una vez importado ya estaríamos conectados.

*Importante tener la boca ethernet1 conectados a nuestro router.

Nosotros nos podemos conectar por WiFi a nuestro nuevo router, o incluso a las bocas 2,3,4 y 5. Esto es una configuración muy básica, a partir de aquí puedes hacer mucho más.

Disfrutalo!
