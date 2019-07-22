# Manejo de Usuarios/Roles

Para hacer un manejo de usuarios y roles utilizamos **Spring Security** de Spingboot.

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
		
El cual nos pide implemntar una clase implemente la interfaz UserDetailsService la cual nos hace implementar el siguiente metodo:

		public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException

Lo implementamos a raiz de la tabla _user_app_ (no la llamamos simplemente User por motivos de palabras reservadas).
Este metodo nos hace devolver un objeto que posee user, pass (encriptada) y roles que posee. Los roles se encuentran en la tabla _role_app_ y se relaciona con el usuario a traves de la tabla _users_roles_ .

Spring security tambien nos da la posibilidad de manejar permisos de acuerdo a sus roles.
A traves de anottations que nos provee springframework podemos inyectar una clase de configuración, en nuestro caso 

		class SecurityConfig extends WebSecurityConfigurerAdapter
		
El cual debemos implementar el metodo configure en el cual le podemos agregar una linea como 
	
		.antMatchers("/alojamiento/delete/**").hasRole("ADMIN")
		
Para indicarle al framework de esta manera que a ese endpoint REST solo lo pueden acceder los usuarios de role "ADMIN".
Por otro lado para el registro de usuarios lo podemos manejar a nuestra manera en este caso ingresamos el usuario en la tabla user_app,
la password la encriptamos bajo la clase BCryptPasswordEncoder la cual nos provee spring security.