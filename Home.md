# Instrucciones de configuración

De cara a poder configurar nuestro ColorControl o Venus GX para poder usar el programa CargaCoche de cara a usar los excedentes de nuestro sistema fotovoltaico para alimentar un coche eléctrico (o en su caso un termo o cualquier otro consumo eléctrico importante) es necesario dar unos pasos iniciales que vamos a relatar en este documento.

Lo primero, es configurar una IP fija para nuestro sistema, ya sea un ColorControl o un Venus GX. Para esto se hace necesario el acceder también a nuestro router doméstico. Existe mucha documentación en la red al respecto del acceso a los routers de los distintos operadores de Internet, por lo que no me voy a centrar en ello en este documento. Baste con saber que todos los routers del mercado vienen configurados con **DHCP**, un protocolo que perite que cualquier equipo que se conecte a la red obtenga una dirección IP de una lista de éstas que está configurada en el router. Si queremos que un equipo siempre tenga la misma dirección IP basta con hacer lo que se llama una **reserva de DHCP** en la configuración del router, de manera que siempre reciba la misma IP y nos podamos conectar a él desde cualquier navegador usando siempre esa dirección. Normalmente los router suelen estar configurados con la IP **192.18.1.1** y suelen empezar a dar direcciones por DHCP a partir de una dirección más alta, la .50 o similar.

Para poder hacer una reserva de DHCP, necesitamos saber el nombre del equipo o su MAC (dirección física en un formato de 6 cifras hexadecimales de 2 dígitos, al estilo de 8a:bc:df:12:34:56). En el caso del Venus o el ColorControl, la información de la MAC está en una etiqueta que viene pegada al equipo. También si tenemos activado el punto Wifi que incluyen, en el nombre las últimas 3 cifra se corresponden con los últimos 3 dígitos de la MAC, por ejemplo, en mi caso la Wifi es algo similar a venus-HQxxxxDABRK-ABC y éste ABC se corresponde con los últimos dígitos de la MAC, facilitando el encontrarlo entre los dispositivos que están conectados a nuestro router para facilitar el asignarles una reserva DHCP, en mi caso está configurado en la IP .12 (omitiré el resto de la dirección tipo 192.168.1. a partir de ahora ya que dependerá de la configuración de la red de cada uno).

Los siguientes pasos con respecto a la configuración de nuestro equipo es habilitar el ponernos como superusuarios para poder habilitar el acceso por **SSH** y la **clave de root**. Para ello hemos de ir al menú de configuración del equipo. Allí puede que nos aparezca en nivel de acceso **Usuario o Usuario e Instalador** y necesitamos ponerlo en modo **Superusuario**, para ello, hemos de dejar pulsado el botón a la derecha unos segundos y entonces nos aparecerá la opción de **Superusuario**. Una vez elegida, nos aparecerá debajo de ella la opción de poner la clave de root y habilitar el SSH en LAN. como en la imagen siguiente:

![SuperUsuario](https://cine.no-ip.info/imagenes/Superusuario.png)

En la parte del **Set root password** que cada cual ponga la que prefiera. Es importante tener en cuenta que cuando se actualice nuestro equipo esta clave se resteará, por lo que para poder volver a conectarnos tendremos que establecerla de nuevo.

Salimos de la configuración General y dentro de configuración, casi en la parte más baja de la lista tenemos la opción de servicios, donde deberemos de habilitar las dos opciones de **MQTT**, aunque en principio la usaremos solo en modo

Texto simple, pero es posible que en breve usemos la opción SSL.
![Servicios](https://cine.no-ip.info/imagenes/Servicios.png)

Una vez realizado ésto, ya tenemos la primera parte de la configuración de nuestro equipo realizada. Al menos la parte de configuración que podemos realizar desde la consola, en modo remoto en el Venus Gx o directamente en la pantalla en el caso del ColorControl.

Para configurar el SonOff Dual R2, lo primero es [tasmotizarlo](https://tasmota.github.io/docs/devices/Sonoff-Dual-R2/), lo que si requiere de unos conocimientos un poco más avanzados aunque mínimos.

Una vez le hayamos instaldo el Tasmota, tendremos que configurarle nuestra Wifi usando los pasos descritos en su web de [configuración inicial](https://tasmota.github.io/docs/Getting-Started/#initial-configuration).

Una vez realizado este proceso, lo siguiente es asignarle también una IP fija en nuestro router de manera similar a como lo hicimos con nuestro Venus o ColorControl GX, para ello hemos de averiguar la MAC de nuestro SonOff o al menos parte de ella. Cuando lo tasmotizamos al arrancar se pondrá por defecto en modo AP y mostrará parte de la MAC al final del nombre del SSID de la Wifi, por lo que con eso nos debería de bastar para localizarlo en nuestro router y asignarle otra IP, digamos que será la **.13**.

Una vez hecho, nos conectamos con un navegador al SonOff, entramos en **Configuración, Recuperar Configuración** y elegimos el fichero _Config_CargaCoche_11.0.0.dmp_ (es posible que este fichero cambie de nombre a medida que vayamos actualizando la versión del Tasmota en el SonOff, actualmente en la versión 11.0.0) y le damos a **Start Restore**.

![Restore](https://cine.no-ip.info/imagenes/ConfigSonOff.png)

Posterior a ésto, tendremos que volver a [configurarle](https://tasmota.github.io/docs/Getting-Started/#initial-configuration) nuestra wifi como hicimos después de instlarle el Tasmota.

Después de esto el equipo se reiniciará en unos segundos y ahora solo tendremos que volver al menú de **Configuración, MQTT**, y en el campo **host** poner la IP que le asignamos a nuestro Venus/ColorControl, en nuestro caso la .12.

Con estos pasos terminamos la parte _sencilla_ de configuración donde principalmente hemos usado los interfases de usuario de nuestros dispositivos para su configuración. Ahora ya tenemos que meternos en modo comando dentro de nuestro equipo para cargar el programa, sus librerías y asegurarnos de que arranca de nuevo cuando Victron manda una actualización a nuestros equipos y causa el reinicio de éstos.

Para esta parte es necesario usar un programa para poder acceder por ssh a nuestro equipo. Si eres novato, el [Mobaxterm](https://mobaxterm.mobatek.net/) puede ser un buen comienzo, ya que nos facilitará la copia de ficheros desde nuestro PC al equipo.

Lo primero, tendremos también que usar un editor dentro del equipo. Para ello recomiendo el nano que viene instalado en el Venus OS y que nos facilitará la vida. Empezaremos editando el fichero .bashrc que hay un nuestra carpeta /home/root que es nuestro home. Tenemos que irnos al final de dicho fichero y añadir las siguientes líneas:

`export Victron=nuestroid  `  
`export PYTHONPATH=~/lib  `  
`export VISUAL=nano`  

Salimos del nano sencillamente con un _Ctrl + x, 'y' y enter_.

La variable Victron es el identificador de nuestro sistema y lo podemos sacar de la consola web en la opción de **Ajustes, General**.
![Ajustes](https://cine.no-ip.info/imagenes/VictronID.png)

Lo segundo es crear la carpeta lib en nuestro home y copiar allí el programa _CargaCoche2.py_, el fichero de configuración, **config.py**, y también el _pytz.tgz_ que los tenemos en el repositorio del git de donde supongo estas leyendo este fichero. Una vez copiados, procedemos a descomprimir la librería pytz usando desde la carpeta lib el comando `tar xzvf pytz.tgz`. Ésto nos creará una carpeta llamada pytz en lib. Después podemos proceder a eliminar el fichero _pytz.tgz_.

Ahora nos queda configurar los parámetros en el fichero _config.py_, para lo cual volveremos a usar el nano.

El fichero de configuración por defecto contiene esta información:

`    # -*- coding: utf-8 -*-`  
    `""" Configuración de variables del sistema`  
    `"""`  
    `# Referencia interna de nuestra instalación, necesaria para conocer el estado de la batería y del consumo`  
    `VictronInterna = 'nuestraID'`  
    `# Dirección IP del Venux/ColorControl GX en caso de que el programa se use en otro equipo. En caso contrario dejar el actual`  
    `Venus = 'localhost'`  
    `# Dirección de Email a donde mandar los correos de estado`  
    `Email = 'NuestroCorreo@electronico.com'`  
    `# Clave del correo`  
    `Clave = "nuestraclave"`  
    `# Hora de comienzo`  
    `Inicio = 10`  
    `# Hora de final de carga FV`  
    `Final = 19`  
    `# Hora de inicio de carga de Red`  
    `InicioRed = 0`  
    `# Hora de finalización de carga de Red que coincide con fin tarifa valle`  
    `FinalRed = 8`  
    `# Potencia pico que no se quiere sobrepasar. En nuestro caso, la que da el inversor de las baterías y al que sumaremos la que dan las placas`  
    `PotenciaMax = 4500`  
    `# Potencia que usa el PR`  
    `PotenciaPR = 3000`  
    `# Potencia mínima cuando usamos el PR. Para que corte en caso de considerar que el coche ya no está cargando`  
    `PotenciaMinPR = 500`  
    `# Potencia que produce la FV mínima para que nos salga a cuenta conectar el coche y no nos limitemos a ciclar la batería`  
    `PotenciaFVMin = 400`  
    `# Margen de batería (%) sobre el SOC Mínimo para comenzar la carga`  
    `Margen = 30`  
    `# Para saber si comprobamos o no el estado de la resistencia de la termosolar`  
    `Placa = True`  
    
Aquí hemos de poner de nuevo el Identificador Victron de nuestro sistema, la dirección de correo electrónico que vamos a usar para mandar y recibir los mensajes y la clave de dicha cuenta. En el caso de las cuentas de Gmail, hay que usar una contraseña de aplicación. Puedes buscar más información sobre ello en el propio Google. En el caso de otros proveedores de correo supongo que cada uno establecerá su método.

Las variables de InicioRed y FinalRed se usan para cuando activamos la carga nocturna directamente de la red, por defecto fijada en el periodo valle establecido actualmente en la tarifa genérica, de 0 a 8 horas.

Por otro lado tenemos la potencia máxima a usar cuando estemos cargando de la fotovoltaica. Esto dependerá del inversor que tengas montado para manejar las baterías. La idea es que no sobrepase lo que el inversor puede dar más lo que esté suministrando la fotovoltaica, de manera que no tengamos que tirar de la calle para cargar el coche si metemos en nuestra casa otra carga importante.

También tenemos la potencia estimada de carga de nuestro adaptador schuko o wallbox, en mi caso adaptador schuko de 14A, y también el consumo mínimo que calculamos que puede usar nuestro adaptador de carga. Ésto se usa para desconectarlo si tenemos activada la carga y detectamos que no se está llegando a la potencia definida. En ese caso asumimos que o no hay coche enchufado o ya se ha cargado completamente por lo que desconectamos la carga.

Así mismo, la PotenciaFVMin también nos sirve para decidir que si está entrando menos de esa potencia de las placas, no activemos la carga, puesto que solo estamos descargando la batería y eso contribuye a su deterioro.

Por último, en margen es la cantidad de batería que descargamos para cargar el coche, de manera que nos aseguremos de que tenemos batería para aguantar el consumo del resto de la casa al menos hasta llegar de nuevo al horario valle (las 12 de la noche). En mi caso, con una batería de 5 kWh, asumimos que con un 69% de SOC (estado de carga) podemos aguantar sin problemas.

La variable Placa está preparada para comprobar si tenemos el termo encendido, en caso de que lo estemos controlando con otro SonOff cuyo nombre sea ese. Esto viene de que tengo una placa para solar térmica con una resistencia incluida. En caso de estar conectado, paro la carga del coche para no sobrepasar el consumo máximo durante la noche cuando cargo de red.

Una vez hemos configurado estos parámetros a nuestro gusto, nos queda un último paso. Y es configurar el arranque automático de nuestro programa cuando venga una actualización del Venus OS, que causa un reinicio del equipo. Para ello hemos de crear un fichero llamado rcS.local en /data que contenga lo siguiente:

    #!/bin/sh
    screen -AdmL -Logfile /home/root/lib/Carga.log -S CargaCoche -h 20000 /home/root/lib/CargaCoche2.py
    exit 0

De esa manera, el programa de control de la carga volverá a arrancar cuando el equipo se reinicie.

Si todo ha ido bien, solo tendremos ahora que arrancar nuestro programa usando justamente la segunda línea anterior:

    screen -AdmL -Logfile /home/root/lib/Carga.log -S CargaCoche -h 20000 /home/root/lib/CargaCoche2.py

Esto hace que se cree como otra sesión (screen) donde se ejecuta el programa y saca los mensajes de estado. Para ver si ha ido bien, nos basta con poner el comando tail -60 /home/root/lib/Carga.log. Esto nos mostrará las últimas 60 líneas del fichero de log donde el programa manda sus mensajes. Espera unos segundos después de lanzar el programa antes de ejecutarlo pues tarda un poco en establecer todas las comunicaciones y empezar a mostrar información. Debería de mostrar algo similar a ésto:

    19/03/2022 14:46:33 Arrancamos el Control de Carga
    19/03/2022 14:46:35 SOC Mínimo 69%, Relé1 = False, Relé2 = False, carga = True, flag = False, cargaRed = False, batería 84%, consumo 310W, FV: 376W, PulseTime2: 0s, ACS: 0, ACSPulse: 0, {'Mem2': '69'}
    19/03/2022 14:46:35 SOC Mínimo 69%, Relé1 = False, Relé2 = False, carga = True, flag = False, cargaRed = False, batería 84%, consumo 310W, FV: 376W, PulseTime2: 0s, ACS: 0, ACSPulse: 0, {'Var3': '0'}
    19/03/2022 14:46:36 SOC Mínimo 69%, Relé1 = False, Relé2 = False, carga = 1, flag = False, cargaRed = False, batería 84%, consumo 310W, FV: 376W, PulseTime2: 0s, ACS: 0, ACSPulse: 0, {'Mem1': '1'}
    19/03/2022 14:46:36 SOC Mínimo 69%, Relé1 = False, Relé2 = False, carga = 1, flag = False, cargaRed = False, batería 84%, consumo 310W, FV: 376W, PulseTime2: 0s, ACS: 0, ACSPulse: 0, {'PulseTime2': {'Set': 0, 'Remaining': 0}}
    
La última información que va entre {} son los mensajes que le han llegado a traés del MQTT y que ha procesado. Al principio sencillamente comprueba el estado de algunas variables que se almacenan en el propio SonOff
