# Administracion de archivos

Para la subida y descarga de archivos se implemento en principio las herramientas proporcionadas por **Springboot** .

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
        </dependency>

El cual lo llegamos a finalizar al punto de funcionar de manera local a traves de un service que implementamos llamado **FileStorageService** el cual respondía a dos métodos:

        public String storeFile(MultipartFile file)
        Resource loadFileAsResource(String fileName)

Cuando tuvimos que hacer esto mismo pero en el server no pudimos guardar los files en un administrador de archivos por lo que eliminamos esta clase y optamos por [FileStack](https://www.filestack.com/) el cual si bien era pago, nos proveia una manera rápida (velocidad es lo que estabamos necesitando) y una version gratuita para salir del paso siempre y cuando la aplicación sea chica.

Para implementar esta herramienta creamos un Service llamado **CloudFileService** el cual consta del método:

        public CloudFile uploadCloudFile(MultipartFile mpFile)

El que internamente crea un cliente con FileStack a traves de un API_KEY la cual es privada ya que determina quien se esta comunicando y llama a su metodo _upload_ , este lo sube y nos devuelve la URL en la cual se encuentra alojado el archivo.
Una vez tenido estos datos, los guardamos en nuestra base de datos bajo el nombre _cloud_file_ y se asocia al alojamiento en cuestion, el cual mostrara sus URL asociadas al ser accedido a su DTO.

Para descargar las librerías de FileStack tuvimos que adoptar otro repository en el pom:

    <repositories>
        <repository>
            <id>jcenter</id>
            <url>https://jcenter.bintray.com/</url>
        </repository>
    </repositories>

El cual nos dió pase libre a descargar la dependencia:

        <dependency>
            <groupId>com.filestack</groupId>
            <artifactId>filestack-java</artifactId>
            <version>0.9.0</version>
        </dependency>

Ya con la librería descargada pudimos proseguir con las pruebas y invocaciones.