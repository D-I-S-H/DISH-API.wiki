# Running DISH with Docker Compose

Follow these steps to set up and run the project using Docker and Docker Compose:

---

## Prerequisites

Ensure you have the following installed on your system:
- [Docker](https://www.docker.com/products/docker-desktop) (version 20.10 or later)
- [Docker Compose](https://docs.docker.com/compose/install/) (version 2.x or later)

---

## Steps to Run the Project

### 1. Clone the Repository
Clone the project repository to your local machine:
```sh
git clone git@github.com:D-I-S-H/DISH-API.git
cd DISH-API
```
### 2. Build and Start the Containers
Run the following command to build and start the project:
```sh
docker-compose up --build
```
### 4. Access the Application
By default, the application runs on port `8080`.  
Access it at `http://localhost:8080`

---

# Running DISH with Docker
## Prerequisites
Ensure you have the following installed on your system:
- [Docker](https://www.docker.com/products/docker-desktop) (version 20.10 or later)

---
### 1. Clone the Repository
Clone the project repository to your local machine:
```sh
git clone git@github.com:D-I-S-H/DISH-API.git
cd DISH-API
```
### 2. Build the Docker image
```sh
docker build -t dish-api .
```
### 3. Run the Docker Container
Run the container with the necessary environment variables, ports, and volume mounts:
```sh
docker run -d \
  -p 8080:8080 \
  -p 2222:2222 \
  -e RUNNING_IN_DOCKER=true \
  -e DATABASE_URL=jdbc:sqlite:/app/Database/dish.db \
  -v "$(pwd)/Database:/app/Database" \
  --name dish_backend dish-api
```
### 4. Access the Application
By default, the application runs on port `8080`.  
Access it at `http://localhost:8080`

