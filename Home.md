# Proyecto de contruccion de un framework MVC en PHP.
<code>composer init</code>

https://getcomposer.org/

https://librosweb.es/libro/composer/

## Extensiones necesarias, utilizando composer(gestor de paquetes para php)
<pre>
  "require": {
        "php-di/php-di": "^6.0",
        "nikic/fast-route": "^1.3",
        "doctrine/common": "^2.10",
        "robmorgan/phinx": "^0.10.6",
        "aura/session": "^2.1",
        "jasongrimes/paginator": "^1.0",
        "kint-php/kint": "^3.0",
        "symfony/validator": "^4.1",
        "respect/validation": "^1.1"
    }
</pre>

* Instalamos los paquetes con:<code> composer install </code> dentro de la carpeta **vendor**
* Instalamos bower via npm (Gestor de paquetes para la web) <code>npm install -g bower</code>
* Ejecutamos el comando <code>bower init</code> y creamos el archivo **bower.json** con la configuración por defecto
* creamos un archivo llamado **.bowerrc** el el raiz del proyecto con la dirección donde queremos que se instalen los componentes. La nueva dirección será la carpeta public.

https://bower.io/ , https://www.arsys.es/blog/programacion/bower-desarrolladores/

* Ahora ejecutamos el comando: <code>bower install --save bootstrap</code>

# Autocarga de clases
* Añadimos al archivo composer.json el siguiente apartado:
<pre>
 "autoload": {
        "psr-4": {
            "Application\\": "app/"
        }
    },
</pre>

**psr-4** Describe las especificaciones de autocarga de archivos desde un path especificado.

Creamos un _Namespace_ que va a partir del _app_ de nuestro proyecto, para que a la hora de cargar archivos no haya conflicto entre los creados por nosotros y los que existan en librerias ya creadas por otros.

https://www.php-fig.org/psr/psr-4/

https://librosweb.es/libro/composer/capitulo-2/cargando-clases-de-forma-automatica.html

Creamos la carpeta app y dentro de ella un archivo llamado helpers.php

modificamos el archivo composer.json y añadimos la propiedad files a autoload que permitirá cargar archivos que no sean clases.

`"files": [
            "app/helpers.php"
        ]`

**Importante!!!!!**

* Ahora ejecutamos el comando `composer dump-autoload` que actualiza el archivo _composer.lock_ para añadir las dependencias de **psr-4** y **files** del autoload

https://librosweb.es/libro/composer/capitulo-2/el-archivo-composerlock.html

**Nota:** El comando dump-autoload actualiza la información del cargador automático de clases. Este comando es útil cuando añades nuevas clases y no quieres ejecutar el comando install o update.

# Contenedor

Utilizaremos el módulo php-di, que es un contenedor de injección de dependencias.
Vamos a puntualizar algunos conceptos:
* Injección de dependencias y containers de inyección de dependencias, no es lo mismo.</p>
* Inyección de dependencias es un método para escribir mejor código.
* Un container es una herramienta para ayudar con la inyección de dependencias.

Creamos un archivo llamado bootstrap en el raiz del proyecto y dentro dos archivos llamados config.php y container.php. El primero contendrá la configuracion del php-di y el segundo carga todos los componentes de la carpeta vendor que instalamos con el _composer.json_(entre ellos php-di) y crea el container.

http://php-di.org/doc/getting-started.html

**Conclusión**: El container nos permite mantener una mayor separación entre las clases. Ya que una clase que necesite a otra no la incluyo en el código, sino que el contenedor se encarga de inyectarla.

# Sistemas de rutas
Creamos una carpeta en el raiz del proyecto llamada routes, donde vamos a crear un archivo llamado web.php que manejará la gestión de rutas de la aplicación.
Para estos menesteres vamos a usar la libreria **FastRoute** (https://github.com/nikic/FastRoute), que nos proporciona una implementación de expresiones regulares basadas en rutas.


# Controladores
Son los que manejan las solicitudes HTTP a una ruta determinada.
Creamos una carpeta en `app/` llamada _controllers_ y dentro de ella creamos el primer controlador llamado _HomeController.php_ (Este controlador manejará las solicitudes GET al home de la aplicación).

# Helpers
contiene archivos con funciones que nos ayudan a reducir código en el resto de la aplicación ya que encapsulan código repetitivo. No son librerias, sino pequeñas funciones de utilidades.

Un ejemplo:
<pre>
<code> function base_apth(string $path): string {`
        `return __DIR__ . '/..//' . ($path ? DIRECTORY_SEPARATOR . $path : $path);`
    `}</code>
</pre>
En este ejemplo vemos una función que maneja el movernos por los directorio de la aplicación y es muy usada a lo largo de la aplicación en diferentes archivos.

# Sistema de migraciones Phinx

Las migraciones nos sirven para tener un control de versiones de nuestra base de datos(https://www.uno-de-piera.com/migraciones-seeds-phinx-php/)

Ejecutamos el siguiente comando: 'vendor\robmorgan\phinx\bin\phinx init' y se crea un archivo de configuración _phinx.yml_ para las migraciones. https://book.cakephp.org/3.0/en/phinx.html

El formato del archivo de configuracion es: **YAML**, formato de serialización de datos legible por humanos inspirado en lenguajes como XML, C, Python, Perl, https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html

En el archivo nosotros vamos a configurar el enviroments 'development'. Esto es para el acceso a la base de datos
<pre>

'  default_database: development
   development:
        adapter: mysql
        host: 127.0.0.1
        name: 'framework-php-di'
        user: root
        pass: ''
        port: 3306
        charset: utf8
'
</pre>

Generamos la siguiente estructuras de carpetas en el raiz del proyecto. `database/migrations` Es donde se guardarán los archivos relacionados con la migración.

Ahora ejecutamos el comando: `php vendor\robmorgan\phinx\bin\phinx create CreateUsersTable ` y se nos genera un archivo con una _function change()_ donde podremos el código para generar la tabla en nuestra migración.

<pre>
<code> public function change()
    {
        $users = $this->table('users');
        $users->addColumn('name','string',['limit' => 80]);
        $users->addColumn('email','string',['limit' => 80]);
        $users->addColumn('password','string',['limit' => 100]);
        $users->addColumn('create_at','datetime');
        $users->addColumn('update_at','datetime',['null' => true]);
        $users->create();
      
    }</code>
</pre>

Ahora llega el turno de la migración y lo realizamos con el siguiente comando: `php vendor\robmorgan\phinx\bin\phinx migrate -e development` (-e de environments) 

Si todo va correctamente se nos crea en la base de datos dos tablas una la de users tal como la definimos y otra con información de las migraciones _phinxlog_ . 

Este otro comando se puede usar para revertir la migración:`php vendor\robmorgan\phinx\bin\phinx rollback -e development` 

# Seed

Módulo utilizado para insertar información de prueba en la base de datos.(https://github.com/fzaninotto/Faker)

Instalamos el módulo ejecutando el comando: `composer require fzaninotto/faker`

Creamos la carpeta _seeds_ dentro de la carpeta _database_ tal como teníamos indcado en el archivo de configuración _phinx.yml_ del apartado anterior.

Si ejecutamos el comando: `php vendor\robmorgan\phinx\bin\phinx seed:create Userseeder` , crearemos el archivo donde pondremos el código que genera los datos para la tabla users.

ejempo de run()
<pre>
 public function run()
    {
        $faker = Faker\Factory::create();
        $data = [];
        for($i = 0; $i < 10; $i++){
            $data[] = [
                'name'      => $faker->name,
                'email'     => $faker->email,
                'password'  => sha1($faker->password),
                'create_at' => date('Y-m-d H:i:s'),
            ];
        }
        $this->insert('users', $data);
    }
</pre>

Una vez creado el código para la función run() ejecutamos el comando: `php vendor\robmorgan\phinx\bin\phinx seed:run -e development` y se generan los datos automaticamente.

# Doctrine (ORM)

Un ORM (Object Relational Mapping) es una técnica de programación que convierte datos entre sistemas de tipos, entre un lenguaje de programación orientado a objetos y una base de datos relacional. El resultado es una base de datos orientada a objetos que puede usarse desde el lenguaje de programación utilizado: las clases son tablas de la base de datos y los objetos son registros. Así resulta más fácil crear y manipular tablas y datos.
https://www.doctrine-project.org/projects/doctrine-orm/en/latest/

En nuestro proyecto la configuración de archivos que utiliza para funcionar consiste en: _app/Providers/Doctrine.php_ , Este archivo se encarga de la comunicación con la base de datos mapeada.
El el constructor cargamos la configuración que va a cogerla en _app/Config/database.ini_

Ahora incluimos en el array asociativo del archivo de configuración del container(bootstrap/config.php) una función que devuelve una instancia del Doctrine con la configuración de la base de datos. 
Por último lo inyectamos en el homeController y tenemos disponible el acceso a la base de datos para la aplicación.

Continuamos desarrollando el _doctrine.php_

## Modelos, Entidades y Anotaciones
Creamos la siguiente estructura de archivos _app\Models\Entities_ Y dentro de ella añadimos los archivos que representan las entidades que vamos a usar en el proyecto.

**Las anotaciones** de doctrine son un mecanismo potente que permite desde indicar en nuestras entidades los tipos de campo y datos de validación de los mismos hasta "anotar" información sobre el nombre de qué tabla se generará para la entidad o el repositorio que queremos enlazar a la misma. Pudiendo crear nuestras propias anotaciones adaptadas a la lógica de negocio que necesitemos. 

Ejemplo:

<pre>
namespace Application\Models\Entities;

use Doctrine\ORM\Mapping as ORM; //Uso un alias para las anotaciones
use Symfony\Component\Validator\Constraints as Assert; //Para las validaciones
//Usamos el sistema de notaciones que ya habíamos configurado en Doctrine.php

/**
 * @ORM\Entity
 * @ORM\Table(name="users)
 */
class User {
    /**
    * @ORM\Id
    * @ORM\Column(type="integer")
    * @ORM\GeneratedValue(strategy="IDENTITY")
    * @var
    */
    protected $id;

    /**
     * @ORM\Column(type="string")
     * @Assert\NotBlank(
     *  message="El nombre no puede estar vacío"
     * )
     * @Assert\Length(
     *  min="2"
     *  miMenssage="El nombre debe tener al menos dos caracteres"7
     * )
     */
    protected $name;

    /**
     * @ORM\Column(type="string")
     * @Assert\NotBlank(
     *  message="El correo electrónico es requerido"
     * )
     * @Assert\Email(
     *  message="El correo electrónico no es válido"
     * )
     */

    protected $email;

     /**
     * @ORM\Column(type="string")
     * @Assert\NotBlank(
     *  message="El password no puede estar vacío"
     * )
     * @Assert\Length(
     *  min="6"
     *  miMenssage="El password debe tener al menos seis caracteres"7
     * )
     */
    protected $password;

    /**
     * @ORM\Column(type="datetime")
     */
    protected $created_at;

    /**
     * @ORM\Column(type="datetime")
     */
    protected $updated_at;

    public function __construct(){
        $this->created_at = new \DateTime(now);
    }

}
</pre>

como las variables son protegidas tenemos que acceder a ellas desde getters y setters. Para ello creamos una clase abstracta Entity de donde heredan las Entities. Este archivo(_Entity.php_) está situado el la misma carpeta que las entidades. 

Por último dsde HomeController podemos acceder a la base de datos(la que sea) de una manera sencilla. 
<pre>
 public function index(){
        $user = $this->doctrine->em->getRepository(User::class)->find(1);
    }
</pre>

https://www.doctrine-project.org/projects/orm.html

https://diego.com.es/introduccion-a-doctrine-orm

# Twig, motor de plantillas

https://twig.symfony.com/doc/2.x/

Creamos un archivo en la carpeta Providers llamado _View.php_  . Lo colocamos en Providers porque la igual que Doctrine nos proporciona acceso a la  base de datos, View.php nos proporciona las plantillas visuales de la aplicación.

A parte de las carpetas y archivos ya creados, habrá que crear una carpeta resources que contendrá las vistas y otra llamada Utils donde ponderomos un archivo llamado _TwigFunctions.php_ que contendrá funciones que nos hrán falta para el uso de los templates de Twig.

La clase View la acrgo en el container en el archivo Bootstrap/config.php como ya hicimos antes con Doctrine. Esta clase contiene el método render que utilizaremos para renderizar las vistas.

# Ejecutar el servidor PHP

Ejecutamos en el directorio del proyecto el siguiente comando:
` php -S localhost:5000 -t=public`

Indicamos el número de puerto y el directorio de entrada

# Preguntas
<pre>
` HomeController::class =>function() {//¿¿Estoy creando una función constructora estatica??
        return new HomeController;
    }`
</pre>