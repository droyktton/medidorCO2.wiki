El medidor es minimalista. Tiene la ventaja de ser muy portable, por su autonomía con batería y porque no necesita conectarse a nada si lo que necesitamos es una medición instantánea, in-situ, de la concentración de CO2, así como de la temperatura y humedad. 

Extensiones y variantes posibles:

* **Bluetooth**: Sería útil para enviar datos a un smartphone o computadora cercana sin usar cables, y poder registrar y/o visualizar la serie temporal completa de medidas. Los módulos Bluetooth para Arduino se consiguen en tiendas locales, y existen aplicaciones para recibir datos vía Bluetooth en smartphones. En la computadora hay muchas mas posibilidades para la adquisición de datos vía Bluetooh. La ventaja es que no necesitamos internet en el momento, pero debemos prestar atención al consumo del módulo. 

* **Wifi**: el problema del Bluetooth o el USB es que necesita conectarse a un dispositivo conectado a internet para poder enviar los datos a la nube y accederlos en forma remota. Con una placa con Wifi solucionamos este problema haciendo que se conecte ella directamente a internet, el "internet de las cosas". Estas placas se consiguen y son relativamente económicas. Una desventaja es que necesitamos una red a la cual se pueda conectar la placa y atender al consumo de la misma.

* **Semáforo**: un led RGB podría indicar con sus colores rojo-rde-azul los tres rangos de concentración de CO2. Sería visible desde lejos, cosa que no ocurre con el LCD usado. Además, si uno no necesita el número, se podría directamente apagar el LCD y dejar solo el led RGB, incrementando apreciablemente la autonomía del medidor. De hecho, lo que más consume en el medidor es el LCD económico que usamos.

* **Otras pantallas**: hay pantallas un poco más caras pero bastante mejores que la que usamos, de bajo consumo, que se ven mejor y que son más fáciles de fotografiar. También algunas son mucho más grandes permitiendo presentar más información, Uno podría mostrar por ejemplo, tendencias de aumento o disminución de alguna cantidad e inclusive un gráfico simple.

* **Placa Arduino**: hay placas Arduino mucho más pequeñas que la que usamos, con las cuales podemos reducir apreciablemente el tamaño del medidor. En la web apareció recientemente un reloj sensor NDIR de CO2, como para darse una idea de que estamos hablando. 

* **Gabinete**: en la versión actual la batería queda afuera del medidor, conectada por un cable. Esto puede resultar un tanto incómodo si uno transporta mucho el medidor. Se podría rediseñar el gabinete para meter adentro o sujetar por fuera la batería.

* **Sensor**: hay sensores NDIR más económicos, ver lista de [medidores parecidos](https://github.com/droyktton/medidorCO2#medidores-parecidos).

* **Sensores NDIR en Argentina**: son difíciles de conseguir, y para peor, circulan a la venta unos defectuosos. Sería genial que haya un canal de importación masiva de sensores con reducción de impuestos para poder armar muchos más medidores, del estilo ROECYT a través de instituciones, y que se puedan repartir a constructores. Sería bueno que cada escuela, cada lugar de trabajo, cada lugar de atención al público, cada transporte, cada negocio, cada restaurant, cervecería o café, etc, disponga de uno para mostrarle a la gente que ocupa cada interior que en ese lugar se cuida la calidad del aire. Una inversión útil más allá de la pandemia, para la salud en general.
 

