## Objetivo Acordado con el docente:
* En una landing page veo los productos disponibles para ser comprados (previamente cargados por script). Luego agrego un producto nuevo y aparece en mi landing page con productos disponible.

## [Diagrama de Arquitectura](https://github.com/barreirogustavounq/Gaming-Libre/wiki/Arquitectura)

## Backend
Los componentes principales del backend son :  
* _User.java_
* _Product.java_

Los Usuarios ademas de contener la información personal tal como nombre, apellido, nombre de usuario, mail, entre otros. Contienen listas de Productos las cuales son Favoritos, productos comprados, carro de compra. Los productos poseen únicamente información propia. Cada modelo contiene su repositorio el cual se encargara de realizar las transacciones con la base de datos. en la capa de servicios tenemos los _Services_ que harán de intermediarios entre los _controllers_ y los _repositories_.  

## Frontend
Los componentes principales del frontend son:
*  Home.jsx : Corresponde a la pantalla de inicio 
* Login.jsx : Aquí los usuarios que estén registrados podrán iniciar sesión. 
* Register.jsx : Aquí las personas podrán registrarse 
* AddProduct.jsx : Corresponde a un formulario donde los usuarios podrán agregar productos para vender.
* ResultSearch.jsx : Ésta pagina nos mostrara un resultado de la búsqueda de producto que el usuario realice. 
* UserDetails.jsx : Aquí se reflejara la información del usuario. 

## Caso de Uso Prueba de concepto
* El usuario entra a la aplicación ve un listado de productos.
* El usuario se registra, posteriormente inicia sesión en la aplicación.
* El usuario realiza una búsqueda por nombre de un producto 
    