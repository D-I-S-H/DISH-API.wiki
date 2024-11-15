# Running the DISH Project with Java

Follow these steps to set up and run the DISH project using Java 17 and Gradle.

---

## Prerequisites

Ensure you have the following installed on your system:
- [Java 17 JDK](https://adoptium.net/) (or any other distribution of Java 17)

---

## Steps to Run the Project

### 1. Clone the Repository
Clone the project repository to your local machine:
```sh
git clone git@github.com:D-I-S-H/DISH-API.git
cd DISH-API
```
### 2. Build the project
```sh
./gradlew build
```
### 3. Run the project
```sh
./gradlew bootRun
```
### 4. Access the Application
By default, the application runs on port `8080`.  
Access it at `http://localhost:8080`

---

## Running .jar file
### 1. Build the project
```sh
./gradlew build
```
### 2. Run the .jar file in `build/libs`
```sh
java -jar build/libs/dish-VERSION.jar
```
Where `VERSION` is the current version in `build.gradle`

---

## Cleaning the project
To remove all generated build files, use:
```sh
./gradlew clean
```