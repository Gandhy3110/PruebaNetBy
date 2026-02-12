# SistemaInventarioPrueba

## Requisitos

### Backend
- .NET 8.0
- Visual Studio 2022
- SQL Server

### Frontend
- Nodejs
- Angular 

## Ejecucion del Backend
- Ejecutar el script de base de datos
- Abrir la solucion encontrada en ServicioProductos/SistemaInventarios
- Asegurarse que el proyecto de inicio sea SistemaInventarios.ProductosApi
- Revisar que el archivo SistemaInventarios.ProductosApi/appsettings.json en DefaultConnection tenga la cadena de conexion a la base de datos que se va a utilizar
- En caso de querer cambiar los puertos del API (no recomendable) ir a SistemaInventarios.ProductosApi/Properties/launchSettings y cambiarlos en applicationUrl
- Correr la aplicacion en https (https://localhost:7040)
- Abrir la solucion encontrada en ServicioTransacciones/SistemaInventarioTransacciones
- Asegurarse que el proyecto de inicio sea SistemaInventarioTransacciones.Api
- Revisar que el archivo SistemaInventarioTransacciones.Api/appsettings.json en DefaultConnection tenga la cadena de conexion a la base de datos que se va a utilizar
- En caso de querer cambiar los puertos del API (no recomendable) ir a SistemaInventarioTransacciones.Api/Properties/launchSettings y cambiarlos en applicationUrl
- Correr la aplicacion en https (https://localhost:7177)
- Se le quito el swagger, funciona con endpoints

## Ejecucion del FrontEnd
- El proyecto se encuentra en FrontEnd/SistemaInventarioFront/sistema-inventario
- En caso de cambiar los puertos de los apis sistema-inventario/src/app/services/common/global.ts cambiar urlProductos o urlTransacciones dado el caso
- Abrir en una terminal el proyecto
- Ejecutar npm install 
- Ejecutar ng serve
- Abrir http://localhost:4200 para ejecutar la aplicacion
## Evidencias
### Pantalla de Inicio
<img width="1600" height="751" alt="image" src="https://github.com/user-attachments/assets/7cd061b9-3e90-4b44-89f5-cf70604db5ef" />

### Listado de productos con paginacion
<img width="1577" height="734" alt="image" src="https://github.com/user-attachments/assets/b7485951-027c-4ed9-a254-84deca52eba6" />


### Pantallas para creacion de productos

<img width="1600" height="752" alt="image" src="https://github.com/user-attachments/assets/fc65dbbf-f0f1-4a63-bc9c-014bf158505b" />

<img width="1599" height="747" alt="image" src="https://github.com/user-attachments/assets/465b0515-3d1d-4f40-873b-7165c965ce0b" />

<img width="1600" height="745" alt="image" src="https://github.com/user-attachments/assets/08bfdc88-adeb-4fa1-be62-78a034d3cc7d" />

<img width="1600" height="749" alt="image" src="https://github.com/user-attachments/assets/4795060e-fbff-428c-9519-75ac716090e8" />

<img width="1600" height="748" alt="image" src="https://github.com/user-attachments/assets/7b965571-eb62-4825-ab3f-8b6a1dc835dd" />

### Pantalla para actualizacion de productos

<img width="1600" height="746" alt="image" src="https://github.com/user-attachments/assets/9e1cb1c9-ce2b-41f2-b487-61aa14dcec37" />

<img width="1600" height="741" alt="image" src="https://github.com/user-attachments/assets/6178ac1c-a613-4735-a2e7-4848b9602614" />

### Eliminacion de productos

<img width="1600" height="740" alt="image" src="https://github.com/user-attachments/assets/0ddfdc90-3c5a-4e87-a123-0ee711a21833" />

<img width="1600" height="744" alt="image" src="https://github.com/user-attachments/assets/5aec8a53-45b7-4432-9288-99b84f5b3572" />

### Listado de transacciones con paginacion

<img width="1600" height="744" alt="image" src="https://github.com/user-attachments/assets/06b2ec1c-4757-45dc-acfa-03abcc8e41fc" />

### Pantallas para creacion de transacciones

<img width="1600" height="749" alt="image" src="https://github.com/user-attachments/assets/183c530e-b109-4fb6-9957-d4dd42bcbfdd" />

<img width="1600" height="743" alt="image" src="https://github.com/user-attachments/assets/86dc1a06-ba66-41ff-b6b3-bcc5e880b498" />

<img width="1600" height="745" alt="image" src="https://github.com/user-attachments/assets/e24c2589-eabe-47b6-aae0-fa23d5a943d7" />

- Validacion Stock
<img width="1600" height="749" alt="image" src="https://github.com/user-attachments/assets/7e901468-beef-4f00-9dac-d450c0ebada5" />

### Pantalla para edicion de transacciones
<img width="1600" height="749" alt="image" src="https://github.com/user-attachments/assets/e07596be-9a35-4549-95a1-151d99be1298" />

<img width="1600" height="744" alt="image" src="https://github.com/user-attachments/assets/3480f2ce-2a17-4ae2-ac45-a006226e924f" />

### Eliminacion de transacciones
<img width="1600" height="750" alt="image" src="https://github.com/user-attachments/assets/0987f220-211d-4223-b996-8ca690b174a8" />

<img width="1600" height="745" alt="image" src="https://github.com/user-attachments/assets/d3f790e0-b0c6-40a4-abe0-2dfcd9575c28" />

### Filtros
- Filtro de productos
<img width="1600" height="748" alt="image" src="https://github.com/user-attachments/assets/85e1bfc4-7fc4-45c2-8733-d1fe1e02af67" />
<img width="1600" height="741" alt="image" src="https://github.com/user-attachments/assets/d27cd309-bd77-4c2e-9315-9585c9190cfa" />


- Filtros de transacciones
  - Filtro por productos
    <img width="1600" height="742" alt="image" src="https://github.com/user-attachments/assets/e7e5159a-c560-4b17-98de-4fcf5450f773" />

  - Filtro por fechas
    <img width="1600" height="743" alt="image" src="https://github.com/user-attachments/assets/3b5e7347-bc0f-41a5-88d8-cae9cd6ef595" />

    <img width="1600" height="743" alt="image" src="https://github.com/user-attachments/assets/f4c4c30f-83be-41cb-9f67-7bbdb73b556a" />


