Welcome to the medidorCO2 wiki!

El medidor es minimalista, pero muy portable por su autonomía con batería y porque no necesita conectarse a nada si lo que necesitamos es una medición instantánea, in-situ, de la concentración de CO2, así como de la temperatura y humedad.

Una próxima versión podría incluir:

* Bluetooth: para enviar datos a un smartphone o computadora cercana, y poder guardar y/o visualizar la serie temporal completa de medidas. Los módulos Bluetooth para Arduino se consiguen en tiendas locales, y existen aplicaciones para recibir datos vía Bluetooth en smartphones. En la computadora hay muchas mas posibilidades para la adquisición. La ventaja es que no necesitamos internet.

* Wifi: el problema del Bluetooth es que necesita conectarse a un dispositivo conectado a internet para poder enviar los datos a la nube y accederlos en forma remota. Con una placa con wifi solucionamos este problema haciendo que se conecte ella directamente a internet, el internet de las cosas. Estas placas se consiguen y son relativamente económicas. Una desventaja es que necesitamos una red a la cual se pueda conectar la placa.

* Un led RGB como semáforo: podría indicar con si color tres rangos de concentración de CO2, visibles desde lejos, cosa que no ocurre con el lcd. Además, si uno no necesita el número, se podría apagar el lcd y dejar solo el led, incrementando apreciablemente la autonomía del medidor. De hecho, lo que más consume es el lcd económico que usamos.

* otras pantallas: hay pantallas un poco más caras pero mejores que la que usamos, de bajo consumo, que se ven mejor y que son más fáciles de fotografiar. También algunas son mucho más grandes permitiendo presentar más información, por ejemplo, tendencias de aumento o disminución de alguna cantidad.

* Placa Arduino: hay placas Arduino mucho más pequeñas que la que usamos, con las cuales podemos reducir apreciablemente el tamaño del medidor. En la web apareció recientemente un reloj sensor NDIR de CO2, como para darse una idea de que estamos hablando. 

* Batería y gabinete: en la versión actual la batería queda afuera del medidor, conectada por un cable. Esto puede resultar un tanto incómodo. Se podría rediseñar el gabinete para meter adentro o sujetar la batería.

* Sensor: hay sensores NDIR más económicos, ver lista de proyectos parecidos.

* Falta de sensores NDIR en Argentina: son difíciles de conseguir, y para peor, circulan unos defectuosos. Sería genial que haya un canal de importación con reducción de impuestos para poder armar muchos más medidores para uso masivo. Sería bueno que cada escuela, cada lugar de trabajo, cada lugar de atención al público, cada transporte, cada negocio, cada restaurant, cervecería o café, etc, disponga de uno para mostrarle a la gente que ocupa cada interior que en ese lugar se cuida la calidad del aire.
 

