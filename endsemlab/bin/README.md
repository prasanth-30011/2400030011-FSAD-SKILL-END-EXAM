# Invoice Management System

A Spring Boot application developed for performing CRUD operations on Invoice entities using POST and GET requests with JPA.

## Project Structure

```
com.klef.fsad.exam
├── model/
│   └── Invoice.java          # Invoice entity with JPA annotations
├── repository/
│   └── InvoiceRepository.java # JPA repository interface
├── service/
│   ├── InvoiceService.java   # Service interface
│   └── InvoiceServiceImpl.java # Service implementation
├── controller/
│   └── InvoiceController.java # REST controller with API endpoints
└── InvoiceManagementApplication.java # Main Spring Boot application class
```

## Prerequisites

- Java 11 or higher
- Maven 3.6+
- MySQL Server (or H2 for testing)
- Postman (for testing API endpoints)

## Database Setup

### For MySQL

1. Create a new database named `fsadandexam`:
   ```sql
   CREATE DATABASE fsadandexam;
   ```

2. Update `application.properties` with your MySQL credentials:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/fsadandexam
   spring.datasource.username=root
   spring.datasource.password=root
   ```

## Building the Project

```bash
mvn clean install
```

## Running the Application

```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## API Endpoints

### 1. Add Invoice (POST)
- **URL**: `POST /api/invoices/add`
- **Request Body**:
  ```json
  {
    "invoiceId": 1,
    "name": "Invoice #001",
    "date": "2026-05-02",
    "status": "PENDING",
    "amount": 5000.00,
    "description": "Monthly invoice",
    "customerName": "John Doe",
    "customerEmail": "john@example.com"
  }
  ```
- **Note**: `invoiceId` must be provided manually and cannot be null
- **Response**:
  ```json
  {
    "message": "Invoice added successfully",
    "success": true,
    "data": {...}
  }
  ```

### 2. Get All Invoices (GET)
- **URL**: `GET /api/invoices`
- **Response**: List of all invoices

### 3. Get Invoice by ID (GET)
- **URL**: `GET /api/invoices/{invoiceId}`
- **Example**: `GET /api/invoices/1`

### 4. Get Invoices by Status (GET)
- **URL**: `GET /api/invoices/status/{status}`
- **Example**: `GET /api/invoices/status/PENDING`

### 5. Get Invoices by Customer Name (GET)
- **URL**: `GET /api/invoices/customer/{customerName}`
- **Example**: `GET /api/invoices/customer/John Doe`

### 6. Update Invoice (PUT)
- **URL**: `PUT /api/invoices/update`
- **Request Body**: Complete invoice object with updated values

### 7. Delete Invoice (DELETE)
- **URL**: `DELETE /api/invoices/{invoiceId}`

## Testing with Postman

1. **Import or Create Requests** in Postman with the endpoints listed above
2. **Set Request Headers**: 
   - Content-Type: application/json
3. **Test POST Request**: Add an invoice with invoiceId
4. **Test GET Requests**: Retrieve invoices using various filters
5. **Test PUT Request**: Update an existing invoice
6. **Test DELETE Request**: Remove an invoice

## Invoice Entity Attributes

- **invoiceId** (Long): Unique invoice identifier - Must be provided manually, cannot be null
- **name** (String): Invoice name/description
- **date** (LocalDate): Invoice date
- **status** (String): Invoice status (e.g., PENDING, PAID, OVERDUE)
- **amount** (Double): Invoice amount
- **description** (String): Detailed description
- **customerName** (String): Name of the customer
- **customerEmail** (String): Email of the customer

## Technical Details

- **Framework**: Spring Boot 2.7.5
- **ORM**: JPA/Hibernate
- **Database**: MySQL 8.0
- **Build Tool**: Maven
- **Java Version**: 11

## Notes

- Invoice ID validation: InvoiceId must be provided when adding or updating invoices
- All endpoints return standardized JSON responses with message, success status, and data
- Database tables are automatically created with JPA's ddl-auto set to `update`
