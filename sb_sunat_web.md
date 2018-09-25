# estructura del proyecto

### el codigo del proyecto se encuentra en la carpeta 'src' la cual contiene la siguientes subcarpetas y archivos:
***
## components :
>contiene los componentes reutilizables de la aplicacion web estos a su ves importan a otros componentes entre los cuales esta el componente de 'services' el cual permitira relizar peticiones http a cada componente
## data : 
>contiene archivos js que por ahora no tienen niguna funcion en el proyecto
## hoc :  
>contiene archivos js que por ahora no tienen ninguna funcion en el proyecto
## scenes :  
>contiene las paginas web distribuidas en diferentes subcarpetas , cada pagina importa los componentes que necesita de la carpeta 'components' y otros modulos mas 
***
>contiene el archivo js Private.js el cual contiene las rutas que seran renderizadas
## services : 
>contiene una subcarpeta llamada 'data' la cual contiene archivos json con informacion de prueba
***
>contiene archivos js por cada componente los cuales tienen la funcion de realizar operaciones de lectura , actualizacion, borrado y creacion al servidor 
## App.css : 
> archivo css que se importa en el archivo 'App.js'
## App.js :
> archivo js que contiene el componente principal el cual contiene a otros componentes para ser renderizados , ademas se encarga del router de la aplicion importando el modulo 'react-router-dom' y el modulo 'private' el cual contiene las rutas 
## App.test.js : 
> archivo js que sirve para relizar testeos a la aplicacion 
## index.css : 
>archivo css principal que agrega estilos al todo el sitio web
## index.js : 
>archivo js principal que se encarga de renderizar el componente 'App' en el elemento que tiene por identificador 'root' en el archivo index.html
## logo.svg : 
>imagen que se importa en el archivo App.js pero que no es utilizada
## registerServiceWorker.js :
>tiene la funcion de actualizar el navegagor por cada actualizacion que se realize

***
***
***
***
***
***

# creacion de branch , hacer commit y merge al proyecto 

###creacion de un branch
>para crear un nueva rama se tiene que estar dentro del directorio del proyecto y ejecutar en la consola el siguiene comando 'git checkout -b nombreRama' el nombre del rama debe tener la siguiente estructura 

