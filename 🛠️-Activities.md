## Activities

1. [Team members](#team-members)
2. [Product vision board](#product-vision-board)
3. [Information Gathering](#information-gathering)
4. [Project References](#project-references)
5. [Functional Requirements](#)
6. [Domain Model](#)
7. [Elevator Pitch](#)
8. [High Level Diagram](#)
9. [UI Kit Activity](#)
---
### Team members
- Laura Andrea Castrillón Fajardo
- Johan Samuel Rico Nivia
- David Alejandro Gutierrez Leal
- Samuel Martínez Arteaga
- Laura Restrepo Berrío
---
###  Product Vision Board
<img width="1022" height="843" alt="image" src="https://github.com/user-attachments/assets/1945e797-8005-48a4-b547-2799c19c0007" />

---
### Information Gathering
---
### Project References
---
###  Functional requeriments

<h2>Must Requirements</h2>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th></th>
      <th>Must Requirements</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FR01</td>
      <td>IF the user selects origin and destination points, THEN THE system SHALL PROVIDE the user WITH THE ABILITY TO visualize the selected points on THE map.</td>
    </tr>
    <tr>
      <td>FR02</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO view an interactive map of Medellín that is visible, navigable, and loads correctly.
</td>
    </tr>
    <tr>
      <td>FR03</td>
      <td>IF the destination point is not a metro system station,THEN THE system SHALL add the nearest station to the routing BETWEEN the origin AND destination points.</td>
    </tr>
    <tr>
      <td>FR04</td>
      <td>IF the user selects an origin point and a destination point, THEN THE system SHALL connect the corresponding nodes towards the destination point.</td>
    </tr>
    <tr>
      <td>FR05</td>
      <td>IF a transfer is required when calculating the route BETWEEN the selected stations AND the transfer stations, THE system SHALL display it to the user.</td>
    </tr>
    <tr>
      <td>FR06</td>
      <td>THE system SHALL identify the station in which the user must make the transfer.</td>
    </tr>
    <tr>
      <td>FR07</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO access information on how to make the transfer in a clear and intuitive manner to guide them.</td>
    </tr>
    <tr>
      <td>FR08</td>
      <td>IF selecting a route involves more than one transfer, THEN THE system SHALL display all transfer stations in order.</td>
    </tr>
    <tr>
      <td>FR09</td>
      <td>THE system SHALL BE ABLE TO identify the user using GPS to monitor real-time movement ON the map.</td>
    </tr>
    <tr>
      <td>FR10</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO select one station out of THE three closest stations.</td>
    </tr>
    <tr>
      <td>FR11</td>
      <td>THE system SHALL BE ABLE TO calculate the three nearest stations based on the user's location.</td>
    </tr>
    <tr>
      <td>FR12</td>
      <td>THE system SHALL BE ABLE TO validate that the added location is within the range defined on the map.</td>
    </tr>
    <tr>
      <td>FR13</td>
      <td>THE system SHALL notify the user IF AND ONLY IF the added location fails validation.</td>
    </tr>
    <tr>
      <td>FR14</td>
      <td>THE system SHALL PROVIDE the user WITH THE ABILITY TO add the destination location.</td>
    </tr>
    <tr>
      <td>FR15</td>
      <td>THE system SHALL identify a point on the map by interpreting a user-provided input in the form of coordinates.</td>
    </tr>
    <tr>
      <td>FR16</td>
      <td>THE system SHALL display the stations and routes of the Medellín Metro system organized as interconnected nodes, ensuring their location accuracy is within ±10 meters.</td>
    </tr>
  </tbody>
</table>


<h2>Should Requirements</h2>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th></th>
      <th>Should Requirements</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FR17</td>
      <td>THE system SHOULD BE ABLE TO visually represent connections and transfers between lines.</td>
    </tr>
    <tr>
      <td>FR18</td>
      <td>IF the subway map is displayed, THEN THE system SHALL present all subway lines in different colors.</td>
    </tr>
    <tr>
      <td>FR19</td>
      <td>IF the user accesses the search functionality, THEN THE system SHOULD PROVIDE the user WITH THE ABILITY TO input the name of a station and return matching station names from the internal database within 2 seconds.</td>
    </tr>
    <tr>
      <td>FR20</td>
      <td>THE system SHOULD collect the times between stations using the nodes.</td>
    </tr>
    <tr>
      <td>FR21</td>
      <td>THE system SHOULD calculate the total travel time based on the collection of times BETWEEN the origin station AND the destination station.</td>
    </tr>
    <tr>
      <td>FR22</td>
      <td>THE system SHOULD BE ABLE TO calculate the trip value from the selected service value.</td>
    </tr>
    <tr>
      <td>FR23</td>
      <td>THE system SHOULD BE ABLE TO display the calculated value.</td>
    </tr>
    <tr>
      <td>FR24</td>
      <td>THE system SHOULD BE ABLE TO capture the operating hours from the information contained in the nodes.</td>
    </tr>
    <tr>
      <td>FR25</td>
      <td>THE system SHOULD BE ABLE TO determine whether the user can reach all stations by comparing the estimated travel time with the current time.</td>
    </tr>
    <tr>
      <td>FR26</td>
      <td>IF the user is unable to reach their destination near closing time, THEN the system SHALL display an alert notification to the user.</td>
    </tr>
    <tr>
      <td>FR27</td>
      <td>THE system SHOULD BE ABLE TO display the opening and closing times from the metro system stations.</td>
    </tr>
    <tr>
      <td>FR28</td>
      <td>THE system SHOULD BE ABLE TO display to the user the services offered by each station.</td>
    </tr>
    <tr>
      <td>FR29</td>
      <td>THE system SHOULD BE ABLE TO automatically record the exact time when the trip starts at a station.</td>
    </tr>
    <tr>
      <td>FR30</td>
      <td>IF the user arrives at the destination station,THEN THE system SHOULD BE ABLE TO record the exact arrival time.</td>
    </tr>
    <tr>
    <tr>
      <td>FR31</td>
      <td>THE system SHOULD BE ABLE TO recognize the generated route.</td>
    </tr>
    <tr>
      <td>UR01</td>
      <td> THE system SHOULD display a visible option TO select the language.</td>
    </tr>
    <tr>
      <td>UR02</td>
      <td>THE interface SHOULD allow the user TO choose BETWEEN at least two options: English AND Spanish TO customize the user experience.</td>
    </tr>
    <tr>
      <td>UR03</td>
      <td>THE system SHOULD store the language selection locally to prevent the user from having to reselect it in future uses.</td>
    </tr>
    <tr>
      <td>UR04</td>
      <td>THE user interface SHOULD update immediately or after reloading to display the texts in the selected language.</td>
    </tr>
    <tr>
      <td>UR05</td>
      <td>The system SHOULD provide all visible interface elements (buttons, titles, menus, messages, etc.) WITH THE ABILITY TO be available in both English and Spanish to ensure consistency in language switching.</td>
    </tr>
    <tr>
      <td>UR06</td>
      <td>IF the user has not selected a language previously,THEN THE system SHOULD display a default language (e.g., Spanish) to ensure a functional default experience.</td>
    </tr>
    <tr>
      <td>DBR01</td>
      <td>THE system SHOULD BE ABLE TO save each station on the route in a database.</td>
    </tr>
    <tr>
      <td>DBR02</td>
      <td>THE system SHOULD BE ABLE TO recognize the most frequented stations according to the number of times they are repeated in the different routes created for users.</td>
    </tr>
    <tr>
      <td>DBR03</td>
      <td>THE system SHOULD BE ABLE TO store all trip records in a database.</td>
    </tr>
    <tr>
      <td>DBR04</td>
      <td>THE system SHOULD BE ABLE TO group similar trips (same route) to analyze them collectively.</td>
    </tr>
  </tbody>
</table>


<h2>Could Requirements</h2>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th></th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FR32</td>
      <td>THE system COULD identify the available routes BETWEEN an origin station AND a destination station to show all possible options to the user.</td>
    </tr>
    <tr>
      <td>FR33</td>
      <td>THE system COULD evaluate each route using a weighting algorithm to assess its suitability from different criteria.</td>
    </tr>
    <tr>
      <td>FR34</td>
      <td>THE system COULD recommend the route with the fewest transfers among the available options to minimize the number of line changes.</td>
    </tr>
    <tr>
      <td>FR35</td>
      <td>THE system COULD recommend the route with the lowest estimated cost among the alternatives to optimize the user's expenses.
</td>
    </tr>
    <tr>
      <td>FR36</td>
      <td>THE system COULD recommend the route with the shortest estimated travel time to reduce the total duration from the journey.</td>
    </tr>
    <tr>
      <td>FR37</td>
      <td>THE system COULD calculate the remaining distance to the destination station when the user is moving along the route.</td>
    </tr>
    <tr>
      <td>FR38</td>
      <td>IF the distance is less than 20 meters, THEN the system COULD send a proximity notification to alert the user of arrival.</td>
    </tr>
    <tr>
      <td>DBR05</td>
      <td>THE system COULD store the routes entered by the user in a database to keep a search history.</td>
    </tr>
    <tr>
      <td>DBR06</td>
      <td>THE system COULD retrieve previously entered routes for a user from the database to allow later access.</td>
    </tr>
    <tr>
      <td>DBR07</td>
      <td>THE system COULD display the last three routes entered by the user to provide quick access to the most recent routes.</td>
    </tr>
  </tbody>
</table>

## Deployment, Components, and Data models
### Deployment (in proccess)
<img width="1448" height="679" alt="image" src="https://github.com/user-attachments/assets/a6855f81-fe3c-4547-bb7c-8dab06da8f80" />

### Components (in proccess)

<img width="1220" height="785" alt="image" src="https://github.com/user-attachments/assets/7576baf5-c86d-43f2-963b-b383ca7a916f" />

Components (it needs to be mounted on the chart)

1. Interfaz y acciones del usuario
FR01: Permitir al usuario seleccionar un punto de origen y un punto de destino
FR02: Visualizar un mapa interactivo (claro, navegable con las ubicaciones correctas) de medellín 
FR05-FR08: Mostrar transferencias de forma clara e intuitiva (Camino o color diferentes) Depende de FR06
FR07: Mostrar Información util sobre como hacer la de transferencia
FR10: Seleccionar un punto de los 3 puntos más cercanos Depende de FR11
FR13: Notificar al usuario si es invalida su ubicacion
FR14: Permitir al usuario ingresar el punto de destino 
FR16: Mostrar todas las lineas del metro
FR19: Permitir al usuario ingresar un destino por su nombre
FR23: Mostrar el valor calculado del viaje.
FR26: Mostrar una notificación de alerta si el usuario no puede llegar a su destino cerca de la hora de cierre.
FR27: Mostrar los horarios de apertura y cierre de las estaciones del sistema de metro.
FR28: Mostrar al usuario los servicios disponibles en cada estación.
FR31: Reconocer la ruta generada
FR34: Recomendar la ruta con menos transferencias (Depende 33)
FR36: Recomendar la ruta con menos tiempo (Depende 33)
FR38: Si la persona está a menos de 20 metros, enviarle una notificación de proximidad 

2. Enrutamiento
FR04: Crear la ruta entre el punto de origen y el punto de destino Depende FR01
FR03: Identificar que los puntos seleccionados por el usuario estén dentro del rango
FR06: Identificar transferencias
FR09: Identificar ubicación del usuario desde un GPS
FR11: Calcular 3 puntos más cercanos desde la ubicacion del usuario
FR12: Validar que la ubicacion del usuario este dentro del rango 
FR15: Identificar el punto de destino ingresado por el usuario
FR20: Recopilar los tiempos de viaje entre estaciones utilizando los nodos.
FR21: Calcular el tiempo total de viaje entre estación de origen y destino a partir de los tiempos parciales.
FR22: Calcular el valor del viaje según el servicio seleccionado.
FR24: Capturar los horarios de operación a partir de la información contenida en los nodos.
FR25: Determinar si el usuario puede llegar a todas las estaciones comparando el tiempo estimado de viaje con la hora actual.
FR32: Identificar todas las rutas posibles para ir del lugar de inicio al lugar de destino
FR33: Evaluar las rutas posibles con un algoritmo de pesos desde diferentes criterios (
FR37: THE system COULD calculate the remaining distance to the destination station when the user is moving along the route.

3. Gestión de Bases de datos

DBR01 El sistema deberá ser capaz de guardar cada estación de la ruta en una base de datos.
DBR04 El sistema deberá ser capaz de agrupar viajes similares (misma ruta) para analizarlos colectivamente.
DBR02 El sistema deberá ser capaz de reconocer las estaciones más frecuentadas de acuerdo con la cantidad de veces que se repiten en las diferentes rutas creadas por los usuarios.
DBR03 – Almacenar todos los registros de viajes en una base de datos.
DBR07 - THE system COULD display the last three routes entered by the user to provide quick access to the most recent routes.
DBR06 - THE system COULD retrieve previously entered routes for a user from the database to allow later access.
DBR05 - THE system COULD store the routes entered by the user in a database to keep a search history.
FR29: Registrar automáticamente la hora exacta de inicio del viaje en una estación.
FR30: Registrar automáticamente la hora exacta de llegada a la estación de destino.


4. Accesibilidad
UR01: Mostrar una opción visible para seleccionar el idioma.
UR02: Permitir al usuario elegir entre al menos dos opciones de idioma: Español e Inglés.
UR03: Guardar la selección de idioma localmente para que no sea necesario volver a configurarla.
UR04: Actualizar la interfaz inmediatamente al seleccionar el idioma o al recargar.
UR05: Proveer todos los elementos de la interfaz (botones, títulos, menús, mensajes, etc.) en ambos idiomas.
UR06: Mostrar un idioma predeterminado si el usuario no ha hecho una selección previa.

### Data (in proccess)

<img width="881" height="492" alt="image" src="https://github.com/user-attachments/assets/0a7d7953-552c-4e66-a21a-846080a909a1" />
