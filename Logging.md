== Logging

Para mantener un control de lo que esta pasando por la aplicación decidimos optar por la herramienta de log4j tradicional. Para descargarla necesitamos adicionar la dependencia:

       <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-core</artifactId>
            <version>2.6.1</version>
        </dependency>

Una vez descargada la misma y habiendo creado el file de log4j.properties pudimos configurar el appender de tal manera para que ingrese los datos del appender para comunicarse con la base de datos Postgresql e insertar datos importantes como ser la fecha y hora, el nivel de logging es decir si es a modo 'info'o 'error', y el mensaje descriptivo asi como el lugar del que se desencadenó el mensaje.

Ya configurado esto estamos habilitados a loguear tanto datos informativos como errores dentro de la aplicación de la siguiente manera:

       static Logger log = Logger.getLogger(ClaseEnCuestion.class.getName());

       log.error("Ocurrio un error al realizar cierta acción");

También se empezó loggeando en formato txt para las pruebas locales pero lo desistimos ya que desde el server Heroku no tenemos un lugar para alojar los archivos en formato de texto.