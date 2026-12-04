<div align="center">

<img src="assets/DriveMe-cover.png" alt="DriveMe cover" width="100%" />

# DriveMe

**Ride-hailing back end in Java and Spring Boot: customers request rides, drivers in that area bid on them, and an admin approves drivers and sets area discounts.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/driveme"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/DriveMe/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**DriveMe** connects passengers with nearby drivers, like a small Uber or Careem back end. It was built in two **Scrum sprints** for the *Advanced Software Engineering* course at FCAI, Cairo University, with a focus on **SOLID** principles and **design patterns**:

| Sprint | Deliverable |
|---|---|
| **Sprint 1** | Console application: registration, driver verification, ride requests, offers and ratings |
| **Sprint 2** | Two versions, **console** and **Spring Boot REST API**, adding event logging, area discounts, a discount chain and refactored booking |

## ✨ Features

- **Registration and login** for customers and drivers. Drivers also give a licence and national ID, and stay **PENDING** until an admin approves them.
- **Favourite areas**: drivers subscribe to areas and are **notified** of ride requests starting there.
- **Ride requests and offers**: a customer requests *source → destination*, drivers bid a price, and the customer accepts one offer.
- **Ride lifecycle**: the driver updates their location, arrives and finishes the ride. Every step is recorded in the **admin event log**.
- **Ratings**: customers rate drivers from 1 to 5, and the driver's average rating is shown.
- **Admin**: approve drivers, add **area discounts**, set the current date and day (to trigger holiday and birthday discounts) and view the event log.
- **Discount chain (Decorator)**:

  | Discount | Amount |
  |---|:-:|
  | First ride | 10 % |
  | Admin area discount (destination area) | 10 % |
  | Two passengers | 5 % |
  | Public holiday | 5 % |
  | Customer's birthday | 5 % |

## 🔌 API

The server runs on `http://localhost:8080`. A ready-made **Postman** collection is in `Sprint 2/Sprint2New.postman_collection.json`.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/signUp/customer` | Register a customer (JSON body) |
| `GET` | `/signin/customer/{username}/{password}` | Customer login |
| `GET` | `/customer/{username}/Request` | Request a ride (JSON body: source, destination, passengers) |
| `GET` | `/ListOffers/{username}` | List the offers for the customer's ride |
| `POST` | `/SelectOffer/{username}/{id}` | Accept an offer |
| `POST` | `/driver/addRate/{rate}/{customer}/{driver}` | Rate a driver |
| `POST` | `/signUp/driver` | Register a driver (pending approval) |
| `GET` | `/signin/driver/{username}/{password}` | Driver login |
| `GET` | `/{driver}/addArea/{area}` | Add a favourite area |
| `POST` | `/{driver}/addOffer/{customer}/{price}` | Offer a price for a ride |
| `POST` | `/driver/{driver}/{location}` | Update the driver's location |
| `GET` | `/driver/{driver}/checkArriving` · `/checkFinishing` | Mark arrival / ride finished |
| `GET` | `/approve/driver/{username}` | **Admin**: approve a driver |
| `POST` | `/admin/{area}` | **Admin**: add an area discount |
| `POST` | `/admin/setCurrentDay/{day}` · `/admin/setCurrentDate/{date}` | **Admin**: set the simulated date |
| `GET` | `/admin/viewLog` | **Admin**: view the ride event log |
| `GET` | `/list/customer` · `/list/driver` | List users |

```bash
curl -X POST localhost:8080/signUp/customer -H "Content-Type: application/json" \
     -d '{"username":"sara","mobile":"0100","password":"p1"}'
# sara is sign up in The System And His State ACTIVE
```

> [!NOTE]
> Data is kept **in memory** (singleton lists), so it resets when the server restarts. `/list/driver` and `/list/customer` currently include passwords in their responses, so they are for demo use only.

## 🏗️ Design

<p align="center">
  <img src="Sprint%202/classDiagram.png" alt="Class diagram" width="85%" />
</p>

<details>
<summary>Component and decomposition diagrams</summary>
<br />
<p align="center">
  <img src="Sprint%202/component.png" alt="Component diagram" width="70%" />
  <img src="Sprint%202/decomposition.png" alt="Decomposition diagram" width="70%" />
</p>
</details>

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 11+ |
| **Back end** | Spring Boot 2.6 (spring-boot-starter-web), REST controllers |
| **Design patterns** | Singleton (data stores, admin, event log), Decorator (discount chain), State (user / driver / ride states) |
| **Build & tools** | Maven, Postman collection |
| **Process** | Scrum (2 sprints), Trello, UML class, component & decomposition diagrams |

## 📁 Project Structure

```text
DriveMe
├── Sprint 1/src/                       # console app (sprint 1)
└── Sprint 2/
    ├── Sprint2WithConsole/src/         # console app (sprint 2)
    ├── Sprint2WithWebService/          # Spring Boot REST API
    │   ├── pom.xml
    │   └── src/main/java/Application/
    │       ├── Main.java               # @SpringBootApplication
    │       ├── CustomerController.java  DriverController.java  AdminController.java  EventsController.java
    │       ├── Control/                # Registration, Administrator, DataBase/ (singleton lists, Events)
    │       ├── User/                   # User, Customer, Driver, states
    │       └── Trip/                   # Request, Offer, Ride, Service + Discount decorators
    ├── Sprint2New.postman_collection.json
    ├── *.docx, ASE-…-ProjectDescription.pdf   # SDS, scrum meeting notes, project brief
    └── classDiagram.png  component.png  decomposition.png  trello.jpeg
```

## 🚀 Getting Started

**Prerequisites:** JDK 11+ and Maven 3.6+.

```bash
git clone https://github.com/KhaledAshrafH/DriveMe.git
cd "DriveMe/Sprint 2/Sprint2WithWebService"
mvn spring-boot:run
```

Then import the Postman collection, or use `curl` as shown above. To run the **console** version, open `Sprint 2/Sprint2WithConsole` in your IDE and run `Main`.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Ebrahim Mohammed | [@EbrahimHeggy](https://github.com/EbrahimHeggy) |
| Zeyad Maher | [@ZeyadMaher](https://github.com/ZeyadMaher) |

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
