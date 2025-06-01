**PLATAFORMAS WEB**

**COMPUTACIÓN**

**José David Caraguay Armijos**

**INSTALACIÓN Y CREACIÓN DE BASES DE DATOS EN MONGODB** 

![imagen](https://github.com/user-attachments/assets/6c5ed1dc-7434-41e2-a472-e5f6fbc8aea9)


**¿Qué es MongoBD?**

MongoDB es un sistema de base de datos NoSQL orientada a documentos y de código abierto, este hace uso de una estructura en forma de documentos JSON, se puede almacenar varios tipos de datos además de distribuirse en varios sistemas. El diseño dinámico que brinda MongoDB hace que los usuarios puedan expereimentar una flexibilidad sin igual para poder crear registros de datos, realizar consultas de colecciones de documentos y sobre todo para el análisis de grandes cantidades de información. 

**Características**

- No relacional.
- Escalabilidad.
- Consultas avanzadas.
- Alta disponibilidad.
- Almacenamiento de archivos.

**Ventajas de hacer uso de MongoDB**

- Esquemas de documentos flexibles.
- Instalación sencilla.
- Diseño que facilita el cambio.
- Consultas y análisis potentes.
- Acceso a datos con amplio soporte.

**Requisitos**

- Ubuntu.
- Acceso a una terminal.


**Pasos para instalación de MongoDB en Ubuntu**

**Importar clave pública de MongoDB**

- wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-7.0.gpg

![imagen](https://github.com/user-attachments/assets/5b66a9a7-604d-43ae-a0fd-3b1dad16a20d)


**Crear el archivo de lista de paquetes**

- echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list > /dev/null

![imagen](https://github.com/user-attachments/assets/5cd98208-533c-4564-8919-cb28ab346e8b)

**actualizar los paquetes locales**

- sudo apt update

![imagen](https://github.com/user-attachments/assets/15a587a9-cb30-4447-bc65-d3e7b9763b24)

**Instalar MongoDB**

- sudo apt install -y mongodb-org

![imagen](https://github.com/user-attachments/assets/74396f44-fc6d-48af-a49d-d38747359271)

**Habilitar el servicio de MongoDB**

- sudo systemctl start mongod
- sudo systemctl enable mongod

**Abrir MongoDB**

**Instalación mongodb-compass**

ir a la página oficial y descarga el .deb para Ubuntu:

🔗 https://www.mongodb.com/try/download/compass

   - Selecciona la versión .deb (64-bit)

   - Ubica el archivo descargado en la carpeta Descargas

Ejecutar en el terminal

- sudo dpkg -i mongodb-compass-*.deb

En caso de error de dependecias

- sudo apt --fix-broken install


**Después de la instalación exitosa ejecutar:**


- mongodb-compass

![imagen](https://github.com/user-attachments/assets/3994fbb7-f24e-4c55-bb4b-191660222ea2)

**Comando para verificar si el servicio MongoDB esta activo**

- sudo systemctl status mongod

![imagen](https://github.com/user-attachments/assets/14d65e3e-8a92-473d-8a45-8357148f6b18)


**Comenzar a trabajar en MongoDB**

![imagen](https://github.com/user-attachments/assets/7034173b-6708-4bcb-9dcc-94fc1c7d3ab3)






**BIBLIOGRAFÍA**

- ¿Qué es MongoDB? (2023, March 8). Ibm.com. http://www.ibm.com/es-es/topics/mongodb

- Advantages of. (n.d.). MongoDB. Retrieved June 1, 2025, from https://www-mongodb-com.translate.goog/resources/compare/advantages-of-mongodb?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc&_x_tr_hist=true

- Robledano, A. (2019, October 28). Qué es MongoDB y características. Openwebinars.net. https://openwebinars.net/blog/que-es-mongodb/















