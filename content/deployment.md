---

title: "Deployment"

---



# Deployment



## Docker Deployment



The Task Tracker API runs using Docker Compose with three services.



- NGINX: Handles incoming HTTP requests.

- PHP: Runs the Laravel application using PHP-FPM.

- MySQL: Stores project and task information.



## Starting the Application



From the project folder, run:



`bash ./code/setup.sh`



The setup script prepares Laravel, installs dependencies, configures the database, starts the containers, and runs migrations and seeders.



## Accessing the API



API URL: http://localhost:8000/api



Browser test client: http://localhost:8000/test_client.html



## Checking Containers



Run:



`docker compose -f ./code/docker-compose.yml ps`



The MySQL and PHP services should show healthy status, and NGINX should be running.



## Stopping the Application



Run:



`docker compose -f ./code/docker-compose.yml down`



To remove the database volume and reset stored data, run:



`docker compose -f ./code/docker-compose.yml down -v`



## Deployment Documentation



The project uses Docker Compose to manage the application services and NGINX to make the API accessible through port 8000.


