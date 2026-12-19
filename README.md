🚗 RoadSeva – Government Transport Services Portal





📌 Project Overview



**RoadSeva** is a government transport services management portal inspired by India's Parivahan platform. It is designed to simplify vehicle-related and driving licence services through a centralized digital system.



The application provides REST APIs for citizens and administrators to manage transport-related applications, documents, approvals, payments, and certificates.



The backend is developed using Java, Spring Boot, Spring Security, JWT Authentication, and Oracle Database.



🎯 Objectives



\- Digitize government transport services.

\- Simplify driving licence and vehicle registration processes.

\- Provide secure citizen and administrator access.

\- Manage applications, documents, approvals, and payments.

\- Generate downloadable PDF certificates.

\- Maintain application and service status history.



✨ Key Features



👤 Citizen Module

\- Citizen registration and login.

\- JWT-based authentication.

\- Driving licence application management.

\- Driving licence appointment booking.

\- Driving licence payment management.

\- Driving licence certificate generation.

\- Vehicle registration applications.

\- Fancy number booking.

\- Registration Certificate (RC) management.

\- RC certificate PDF download.

\- Vehicle insurance management.

\- E-Challan management.

\- Citizen service requests.

\- Application status tracking.



🛡️ Administrator Module

\- Secure administrator authentication and role-based access.

\- View and manage citizen applications.

\- Review driving licence documents.

\- Approve or reject applications.

\- Manage driving licence appointments and results.

\- Issue eligible driving licence certificates.

\- Manage vehicle registration approvals.

\- Manage fancy number bookings.

\- Issue and manage RC certificates.

\- Manage vehicle insurance records.

\- Manage E-Challans and service requests.



📄 Document Management

\- Document upload and verification.

\- Driving licence certificate PDF generation.

\- RC certificate PDF generation.

\- Application status and verification tracking.



🛠️ Technology Stack



| Technology         | Purpose                          |

|--------------------|----------------------------------|

| Java               | Backend programming              |

| Spring Boot        | REST API development             |

| Spring Security    | Application security             |

| JWT                | Authentication and authorization |

| Spring Data JPA    | Database operations              |

| Hibernate          | ORM                              |

| Oracle Database    | Data storage		        |

| Maven 	     | Dependency management	        |

| Apache PDFBox      | PDF generation		        |

| Postman            | API testing                      |

| Git \& GitHub       | Version control                  |



🏗️ Architecture



The application follows a layered backend architecture.





Client Application

&#x20;      |

&#x20;      v

REST Controllers

&#x20;      |

&#x20;      v

Service Layer

&#x20;      |

&#x20;      v

Repository Layer

&#x20;      |

&#x20;      v

Oracle Database





Security flow:





User Login

&#x20;   |

&#x20;   v

Authentication

&#x20;   |

&#x20;   v

JWT Token Generation

&#x20;   |

&#x20;   v

JWT Validation

&#x20;   |

&#x20;   v

Role-Based Authorization

&#x20;   |

&#x20;   v

Protected REST APIs







\## ⚙️ Backend Configuration



\- Java 

\- Backend Port: 8085

\- Database: Oracle Database Free

\- Database Schema/User: DATTA

\- Authentication: JWT

\- Password Encryption: BCrypt



🚀 Installation and Setup



&#x20;**1. Clone the repository**





git clone https://github.com/ingoledatta749-arch/roadseva-transport-portal.git





**2. Navigate to the backend project**





cd roadseva-backend





**3. Configure Oracle Database**



Update src/main/resources/application.properties:





server.port=8085



spring.datasource.url=jdbc:oracle:thin:@localhost:1521/FREE

spring.datasource.username=DATTA

spring.datasource.password=YOUR\_DATABASE\_PASSWORD



spring.datasource.driver-class-name=oracle.jdbc.OracleDriver



spring.jpa.hibernate.ddl-auto=update

spring.jpa.show-sql=true





Configure the JWT secret using your application's security configuration. Do not commit database passwords or JWT secrets to GitHub.



**4. Build the project**





.\\mvnw.cmd clean compile





**5. Run the application**





.\\mvnw.cmd spring-boot:run





Backend server:





http://localhost:8085





🧪 API Testing



REST APIs can be tested using Postman.



Example API modules:



| Module                 | API Base Path			        |

|------------------------|----------------------------------------------|

| Admin Service Requests | /api/admin/service-requests                  |

| Vehicle Insurance      | /api/admin/vehicle-insurances                |

| E-Challans             | /api/admin/e-challans                        |

| RC Certificates        | /api/registration-certificates               |

| RC PDF Download        | /api/registration-certificates/{id}/download |



🔐 Security



\- JWT-based authentication.

\- BCrypt password hashing.

\- Role-based authorization (CITIZEN and ADMIN).

\- Protected REST endpoints.

\- Citizen-specific resource access validation.

\- Document verification and approval workflows.



🔮 Future Enhancements



\- Online payment gateway integration.

\- SMS and email notifications.

\- Real-time application tracking.

\- Advanced analytics dashboard.

\- Improved reporting and monitoring.

\- Integration with additional government transport services.



👨‍💻 Developer



**Datta Tryambak Ingole**



Java Full Stack Developer | Fresher



\- GitHub: https://github.com/ingoledatta749-arch

\- LinkedIn: https://www.linkedin.com/in/datta-ingole-364204355

\- Email: ingoledatta749@gmail.com







⭐ If you find this project interesting, consider giving it a star!



**RoadSeva – Simplifying Government Transport Services Through Technology.**



