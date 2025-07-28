## Activities

1. [Team members](#1-team-members)
2. [Product vision board](#2-product-vision-board)
3. [Information Gathering](#)
4. [Project References](#)
5. [Functional Requirements](#)
6. [Domain Model](#)
7. [Elevator Pitch](#)
8. [High Level Diagram](#)
9. [UI Kit Activity](#)
---
### 1. Team members
- Laura Andrea Castrillón Fajardo
- Johan Samuel Rico Nivia
- David Alejandro Gutierrez Leal
- Samuel Martínez Arteaga
- Laura Restrepo Berrío
---
### 2. Product Vision Board
<img width="969" height="951" alt="image" src="https://github.com/user-attachments/assets/107750e0-faa7-405b-9cd8-af4ad658619c"/>

---
### 5. Functional requeriments

<h2>Must Requirements</h2>

<table>
  <tr>
    <th>#</th>
    <th>Requirements</th>
  </tr>
  <tr>
    <td>1</td>
    <td>If the user selects origin and destination points, then the system shall provide the user with the capability to visualize the selected points on the map.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>If the destination point is not a metro system station, then the system shall add the nearest station to the routing between the origin and destination points.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>When the user selects an origin point and a destination point, the system shall connect the corresponding nodes from the origin point to the destination point.</td>
  </tr>
  <tr>
    <td>4</td>
    <td>The system shall display to the user whether a transfer is required during the calculation of the route between the selected stations.</td>
  </tr>
  <tr>
    <td>5</td>
    <td>The system needs to identify the station where the user must make the transfer.</td>
  </tr>
  <tr>
    <td>6</td>
    <td>The system shall provide the user with information on how to make the transfer in a clear and intuitive manner, in order to guide them.</td>
  </tr>
  <tr>
    <td>7</td>
    <td>If selecting a route requires more than one transfer, then the system shall display all transfer stations in order.</td>
  </tr>
  <tr>
    <td>8</td>
    <td>The system shall be able to identify the user via GPS.</td>
  </tr>
  <tr>
    <td>9</td>
    <td>The system shall provide the user with the ability to select one of the three closest stations.</td>
  </tr>
  <tr>
    <td>10</td>
    <td>The system shall be able to calculate the three nearest stations from the user's location.</td>
  </tr>
  <tr>
    <td>11</td>
    <td>The system shall be able to validate that the added location is within the range defined on the map.</td>
  </tr>
  <tr>
    <td>12</td>
    <td>The system shall provide the user with the ability to add the destination location.</td>
  </tr>
  <tr>
    <td>13</td>
    <td>The system shall be able to identify a point on the map from an input.</td>
  </tr>
</table>

<h2>Should Requirements</h2>

<table>
  <tr>
    <th>#</th>
    <th>Requirement</th>
  </tr>
  <tr><td>1</td><td>The system should be able to capture the user's location from a geolocation API.</td></tr>
  <tr><td>2</td><td>The system should be able to identify the value of the user's location on the map.</td></tr>
  <tr><td>3</td><td>The system should be able to show the location on the map.</td></tr>
  <tr><td>4</td><td>The system should be able to visually represent connections and transfers between lines.</td></tr>
  <tr><td>5</td><td>The system should be able to display all subway lines in different colors for easy viewing.</td></tr>
  <tr><td>6</td><td>The system should be able to allow the user to search for stations through a search bar.</td></tr>
  <tr><td>7</td><td>The system should collect the times between stations based on information from the nodes.</td></tr>
  <tr><td>8</td><td>The system should calculate the total travel time based on the collect of time between stations.</td></tr>
  <tr><td>9</td><td>The system should be able to calculate the trip value based on the selected service value.</td></tr>
  <tr><td>10</td><td>The system should be able to display the calculated value.</td></tr>
  <tr><td>11</td><td>The system should be able to capture the operating hours from the information contained in the nodes.</td></tr>
  <tr><td>12</td><td>The system should be able to assess whether the user will be able to reach all stations by comparing the estimated travel time from the current time.</td></tr>
  <tr><td>13</td><td>The system should be able to display an alert notification to the user if they are unable to reach their destination due to proximity to closing time.</td></tr>
  <tr><td>14</td><td>The system should be able to recognize the generated route.</td></tr>
  <tr><td>15</td><td>The system should be able to save each of the stations on the route in a database.</td></tr>
  <tr><td>16</td><td>The system should be able to recognize the most frequented stations according to the number of times they are repeated in the different routes created for users.</td></tr>
  <tr><td>17</td><td>The system should be able to display the opening and closing times of the metro system stations.</td></tr>
  <tr><td>18</td><td>The system should be able to display different schedules by day (weekdays, weekends, holidays).</td></tr>
  <tr><td>19</td><td>The system should be able to display to the user the services offered by each station.</td></tr>
  <tr><td>20</td><td>The system should be able to automatically record the exact time when the trip starts from a station.</td></tr>
  <tr><td>21</td><td>When the user arrives at the destination station, the system should be able to record the exact arrival time.</td></tr>
  <tr><td>22</td><td>The system should be able to store all trip records in a database.</td></tr>
  <tr><td>23</td><td>The system should be able to group similar trips (same route) to analyze them collectively.</td></tr>
  <tr><td>24</td><td>The system should display a visible option to select the language, in order to allow the user to change the application language.</td></tr>
  <tr><td>25</td><td>The interface should allow the user to choose between at least two options: English and Spanish, in order to customize the user experience.</td></tr>
  <tr><td>26</td><td>The system should store the language selection locally (e.g., in user preferences or local memory), in order to prevent the user from having to reselect it in future uses.</td></tr>
  <tr><td>27</td><td>The user interface should update immediately or after reloading, in order to display the texts in the selected language.</td></tr>
  <tr><td>28</td><td>All visible interface elements (buttons, titles, menus, messages, etc.) should be available in both English and Spanish, in order to ensure consistency in language switching.</td></tr>
  <tr><td>29</td><td>If the user has not selected a language previously, the system should display a default language (e.g., Spanish), in order to ensure a functional default experience.</td></tr>
</table>

<h2>Could Requirements</h2>

<table>
  <tr>
    <th>#</th>
    <th>Requirement</th>
  </tr>
  <tr><td>1</td><td>The system could calculate the distance between the user's current location and the nearest station, in order to determine the user's proximity to the transit network.</td></tr>
  <tr><td>2</td><td>The system could estimate the average time it would take a person to walk that distance, in order to inform the user of the required walking time.</td></tr>
  <tr><td>3</td><td>The system could identify the available routes between an origin station and a destination station, in order to show all possible options to the user.</td></tr>
  <tr><td>4</td><td>The system could evaluate each route using a weighting algorithm, in order to assess its suitability based on different criteria.</td></tr>
  <tr><td>5</td><td>The system could recommend the route with the fewest transfers among the available options, in order to reduce the number of line changes.</td></tr>
  <tr><td>6</td><td>The system could recommend the route with the lowest estimated cost among the alternatives, in order to optimize the user's expenses.</td></tr>
  <tr><td>7</td><td>The system could recommend the route with the shortest estimated travel time, in order to reduce the total duration of the journey.</td></tr>
  <tr><td>8</td><td>The system could track the user's position when a route is active, in order to monitor real-time movement.</td></tr>
  <tr><td>9</td><td>The system could calculate the remaining distance to the destination station when the user is moving along the route, in order to determine proximity under 20 meters.</td></tr>
  <tr><td>10</td><td>The system could send a proximity notification when the distance is less than 20 meters, in order to alert the user of arrival.</td></tr>
  <tr><td>11</td><td>The system could display the notification when it has been sent, in order to inform the user visually.</td></tr>
  <tr><td>12</td><td>The system could store the routes entered by the user in a database, in order to keep a search history.</td></tr>
  <tr><td>13</td><td>The system could retrieve previously entered routes for a user from the database, in order to allow later access.</td></tr>
  <tr><td>14</td><td>The system could display the last three routes entered by the user, in order to provide quick access to recent history.</td></tr>
</table>


