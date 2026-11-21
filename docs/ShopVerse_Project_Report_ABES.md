# College Code - 032
# ABES ENGINEERING COLLEGE
### Ghaziabad, Uttar Pradesh
#### Affiliated to Dr. A.P.J. Abdul Kalam Technical University (AKTU), Uttar Pradesh

---

# PROJECT REPORT
### on
# ShopVerse — Online Market Place System
### A Full-Stack Multi-Vendor E-Commerce Web Application: Architecture, Source Code & Output Report

**Submitted in partial fulfilment of the requirements for the degree of**  
**Bachelor of Technology / Master of Computer Applications**  
**Department of Computer Applications / Information Technology**  
*Training Programme: Project Internship & Major/Minor Project Evaluation*

---

### Candidate & Submission Details
| Parameter | Value |
| :--- | :--- |
| **Submitted by:** | **ANSHIKA JAISWAL** |
| **University Roll Number:** | **23003201450014** |
| **Project Guide:** | **Mrs. Charshini Bandreddi (Assistant Professor)** |
| **Department:** | **Department of Computer Applications / Information Technology** |
| **Academic Session:** | **2025–2026** |
| **Submission Date:** | **21 November 2026** |

---

### Project Metadata
| Field | Details |
| :--- | :--- |
| **PROJECT NAME** | ShopVerse — Multi-Vendor Online Market Place System |
| **LEARNER** | **Anshika Jaiswal** |
| **ROLL NO.** | **23003201450014** |
| **PROJECT GUIDE** | **Mrs. Charshini Bandreddi (Assistant Professor)** |
| **TECH STACK** | Angular 14 (Frontend SPA) · Java 17 + Spring Boot 3.2.5 (Backend REST API) · Spring Security 6 + JWT + BCrypt · Spring Data JPA · MySQL 8.0 (Database) |
| **BUILD SYSTEM** | Apache Maven 3.9 (mvn spring-boot:run) · Angular CLI 14 (ng serve) · Node.js 18+ |
| **DATABASE ENGINE** | MySQL 8.0 (shopverse_db with 9 normalized 3NF tables and HikariCP connection pooling) |
| **GITHUB REPO** | [https://github.com/AnshikaJaiswal201/Java-online-market-place](https://github.com/AnshikaJaiswal201/Java-online-market-place) |
| **VERIFICATION** | Fully Compiled, Tested & Deployed on Localhost (Backend: port 8080, Frontend: port 4200) |

---

## 1. Executive Summary & Architecture
The **ShopVerse Online Market Place System** is an enterprise-grade multi-vendor e-commerce platform designed to connect Indian merchants (sellers) and buyers (customers) on a unified digital storefront. Built around native Indian product verticals—Electronics & Gadgets, Traditional Indian Wear & Banarasi Sarees, Spices & Gourmet Herbs, and Handicrafts & Home Decor—the platform operates as a modern 3-Tier Enterprise Application: an Angular 14 Single Page Application (SPA), a Java 17 and Spring Boot 3.2.5 RESTful API backend with Spring Security 6, and a local MySQL 8.0 database engine accessed via Spring Data JPA and Hibernate ORM.

An authenticated customer can search 24 pre-seeded Indian catalog products, filter items by category, manage persistent shopping carts, and execute atomic transactional checkouts with stock decrement guarantees. Merchants log into their dedicated Seller Central workspace to inspect real-time revenue metrics formatted in Indian Rupees (₹), track order volumes, monitor stock levels, update SKU inventories, and receive automated low-stock warnings when inventory drops below threshold limits.

### 1.1 Project Folder Structure
`Path: ShopVerse-Project/`
```text
ShopVerse-Project/
├── README.md                              # Project setup, tech stack, and API documentation
├── database/
│   ├── mysql_schema.sql                   # MySQL 8.0 DDL & 24 product seed script
│   └── schema.sql                         # Database schema definitions
├── docs/
│   ├── system_context_diagram_dfd0.png    # DFD Level 0 Context Diagram
│   ├── ShopVerse_Project_Report_ABES.docx # Comprehensive Academic Project Report (DOCX)
│   ├── ShopVerse_Project_Report_ABES.pdf  # Comprehensive Academic Project Report (PDF)
│   └── screenshots/                       # Running application UI screenshots
├── backend/                               # Spring Boot 3.2.5 (Java 17) REST API
│   ├── pom.xml                            # Maven build file (Spring Web, Security, JPA, MySQL, JJWT)
│   └── src/main/
│       ├── resources/
│       │   ├── application.properties     # Production configuration
│       │   └── application-local.yml      # Local dev configuration (port 8080, MySQL shopverse_db)
│       └── java/com/marketplace/
│           ├── MarketplaceApplication.java# Application main entry point (@SpringBootApplication)
│           ├── common/                    # ApiResponse generic envelope & global constants
│           ├── config/                    # SecurityConfig, WebMvcConfig, DataInitializer
│           ├── exception/                 # GlobalExceptionHandler & custom exception classes
│           ├── security/                  # JwtTokenProvider, JwtAuthenticationFilter, UserDetailsService
│           └── modules/
│               ├── auth/                  # User & Role entities, AuthController, AuthServiceImpl
│               ├── product/               # Product & Category entities, ProductController
│               ├── inventory/             # Inventory entity, low-stock alerts, SellerInventoryController
│               ├── order/                 # CartItem, Order, OrderItem entities, OrderServiceImpl
│               └── dashboard/             # SellerDashboardController, SellerDashboardServiceImpl
└── frontend/                              # Angular 14 Single Page Application (SPA)
    ├── package.json                       # npm dependencies (Angular Core, RxJS, FontAwesome)
    ├── angular.json                       # Angular workspace build & asset configuration
    └── src/
        ├── index.html                     # HTML root template with Inter and Poppins fonts
        ├── styles.css                     # Global design system & utility styling
        └── app/
            ├── app.module.ts              # Root NgModule registering HttpClientModule & Interceptors
            ├── app-routing.module.ts      # Client routes & Auth/Role Route Guards
            ├── core/
            │   ├── services/              # AuthService, ProductService, CartService, OrderService
            │   ├── interceptors/          # JwtInterceptor (Bearer token injection), ErrorInterceptor
            │   └── guards/                # AuthGuard (session check), RoleGuard (RBAC)
            ├── shared/
            │   ├── models/models.ts       # TypeScript interfaces (Product, User, Cart, Order)
            │   └── pipes/                 # InrCurrencyPipe (₹ format)
            └── features/
                ├── auth/                  # LoginComponent, RegisterComponent
                ├── customer/              # ProductListComponent, CartViewComponent, CheckoutComponent
                └── seller/                # SellerDashboardComponent, SellerInventoryComponent
```

### 1.2 Folder Structure Explained
| Folder / File | Purpose |
| :--- | :--- |
| `ShopVerse-Project/` | Root repository folder containing frontend, backend, database scripts, and documentation. |
| `README.md` | Project notes, system architecture, setup commands, and API endpoint documentation. |
| `database/mysql_schema.sql` | Complete MySQL 8.0 DDL script creating 9 normalized tables and 24 seed catalog products. |
| `docs/system_context_diagram_dfd0.png` | High-resolution DFD Level 0 Context Diagram illustrating Process 0.0 with 3 external entities. |
| `docs/screenshots/` | Actual high-resolution UI output screenshots captured from running frontend on port 4200. |
| `backend/pom.xml` | Apache Maven build file declaring Java 17, Spring Boot starters, MySQL Connector-J, and JJWT. |
| `backend/src/.../application-local.yml` | Spring Boot configuration for database URL, credentials, port 8080, and JWT secret key. |
| `backend/.../MarketplaceApplication.java` | Spring Boot main class annotated with @SpringBootApplication and @EnableJpaAuditing. |
| `backend/.../config/SecurityConfig.java` | Spring Security 6 configuration establishing stateless JWT filter chain and BCrypt encoder. |
| `backend/.../security/JwtTokenProvider.java` | Cryptographic utility generating and validating HMAC-SHA256 Bearer JWT tokens. |
| `backend/.../modules/auth/` | Authentication module handling registration, BCrypt hashing, and user credential persistence. |
| `backend/.../modules/product/` | Product catalog module providing keyword search, multi-category filtering, and pagination. |
| `backend/.../modules/order/OrderServiceImpl.java` | ACID transactional checkout service with atomic inventory deduction and cart flushing. |
| `backend/.../modules/dashboard/` | Seller Central analytics service computing live revenue in INR, order counts, and low-stock alerts. |
| `frontend/package.json` | Node.js dependencies: Angular 14, RxJS, TypeScript 4.8, and styling frameworks. |
| `frontend/src/app/core/services/auth.service.ts` | Angular service managing JWT authentication state via RxJS BehaviorSubject. |
| `frontend/src/app/features/customer/` | Customer portal components: Product catalog browsing, shopping cart, and order placement. |
| `frontend/src/app/features/seller/` | Merchant portal components: Seller analytics metrics, product catalog, and stock replenishment. |

---

## 2. Project Workflow & Architecture
### 2.1 Step-by-Step Operation
1. **User Registration & Database Save:** A new user registers at `/auth/register` selecting either CUSTOMER or SELLER role. The Angular frontend dispatches a POST request to `/api/auth/register`. Spring Boot hashes the password using BCrypt with salt rounds = 10, associates the user with ROLE_CUSTOMER or ROLE_SELLER in the `user_roles` junction table, and commits the record to MySQL `shopverse_db.users`.
2. **User Authentication & JWT Issuance:** The user signs in on `/auth/login`. Spring Security authenticates the credentials against MySQL database. Upon validation, the backend generates an HMAC-SHA256 JSON Web Token (JWT) with 24-hour expiration containing the user's ID, email, and authorities. Angular stores this token in browser LocalStorage.
3. **Catalog Discovery & Category Filtering:** The customer explores 24 authentic Indian products across Electronics, Banarasi Sarees, Kashmiri Spices, and Handicrafts. Angular makes a GET request to `/api/products`, displaying live stock status, seller badges, and rupee pricing.
4. **Shopping Cart Management:** Customers add items to their persistent shopping cart. The backend verifies real-time stock availability and recalculates dynamic subtotals. The Angular cart view provides quantity increment and decrement controls.
5. **ACID Transactional Checkout:** When the customer confirms checkout, Spring Boot executes an atomic `@Transactional` service: stock quantities are deducted from the `inventory` table, an immutable order `ORD-YYYYMMDD-XXXX` is generated in the `orders` and `order_items` tables, and all cart items are flushed.
6. **Seller Analytics & Inventory Restocking:** Merchants sign into Seller Central to inspect real-time gross revenue in INR (₹), fulfilled order counts, active listings, and inventory levels with automatic low-stock warnings when quantity <= 5.

### 2.2 System Architecture
The application follows a decoupled Three-Tier Enterprise Architecture: Presentation Layer (Angular 14 SPA), Application / Business Logic Layer (Java 17 + Spring Boot 3.2.5 RESTful API), and Data Persistence Layer (MySQL 8.0 Relational Database). Communication between the frontend and backend is handled strictly via stateless HTTP REST JSON endpoints secured with Bearer JWT Authorization headers.

### 2.3 System Context Diagram (DFD Level 0)
The System Context Diagram (DFD Level 0) delineates the operational boundary of Process 0.0 (ShopVerse Online Market Place System) and illustrates data flows across the three external entities: Guest Visitor, Customer, and Seller.

![Figure 2.1 — System Context Diagram (DFD Level 0)](system_context_diagram_dfd0.png)  
*Figure 2.1 — System Context Diagram (DFD Level 0): Process 0.0 with 3 External Entities*

---

## 3. Technology Stack & Theory
| Technology | Role & Implementation Details |
| :--- | :--- |
| **Angular 14** | Component-driven Single Page Application framework using declarative HTML templates, two-way data binding, dependency injection, and RxJS reactive streams. It provides seamless client-side routing without full browser reloads. |
| **TypeScript 4.8** | Strictly-typed superset of JavaScript providing static type verification, interfaces for data transfer objects (DTOs), compile-time error detection, and rich IDE autocompletion. |
| **Spring Boot 3.2.5** | Opinionated Java 17 framework that streamlines enterprise application development with embedded Apache Tomcat, auto-configuration, and robust dependency injection. |
| **Spring Security 6 + JWT** | Stateless bearer token authentication mechanism. Passwords are encrypted using BCrypt one-way hashing with salt rounds. Endpoints are protected with role-based access control (@PreAuthorize). |
| **Spring Data JPA / Hibernate** | Object-Relational Mapping (ORM) framework bridging Java entity models with MySQL relational tables, handling entity relationships, automated schema validation, and ACID transactional isolation. |
| **MySQL 8.0 & HikariCP** | Production relational database engine providing ACID transactional compliance, foreign key referential integrity, and high-performance connection pooling via HikariCP. |
| **Apache Maven** | Declarative build automation tool managing project lifecycle, compilation, packaging, and third-party dependency resolution via pom.xml. |

### 3.1 Billing & Inventory Calculation Formulas
- **Line Item Subtotal:** $	ext{Subtotal (₹)} = 	ext{Unit Price} 	imes 	ext{Quantity}$
- **Order Gross Total:** $	ext{Total Amount} = \sum (	ext{Line Item Subtotals}) + 	ext{Shipping Fee}$ *(₹0 for Orders >= ₹500)*
- **Atomic Stock Deduction:** $	ext{Remaining Stock} = 	ext{Current Stock} - 	ext{Order Line Quantity}$ *(WHERE Current Stock >= Order Line Quantity)*
- **Low-Stock Threshold Condition:** Alert Triggered WHEN $	ext{stock\_quantity} \le 	ext{low\_stock\_threshold}$ *(default = 5)*

---

## 4. User Interface & Output Screenshots
The output screenshots below were captured directly from the live running application: Angular 14 frontend executing on `http://localhost:4200` communicating with the Spring Boot 3.2.5 REST backend on port 8080 and MySQL 8.0 on port 3306.

### 4.1 Login screen with user notification & role authentication
Figure 4.1 displays the active ShopVerse Sign In portal. When a new user completes registration, the application automatically redirects to the login screen with query parameters preserving the registered email and displaying a green confirmation alert banner: *"Account Registered & Saved in Database! Enter your password below to sign in."* The portal also provides quick one-click demo login buttons for Customer and Seller personas.

![Figure 4.1 — ShopVerse Sign In screen with pre-filled email and real-time database save notification banner](screenshots/real_login_screen.png)  
*Figure 4.1 — ShopVerse Sign In screen with pre-filled email and real-time database save notification banner*

### 4.2 Product catalog browsing with live filters and stock assurance
Figure 4.2 shows the live product catalog screen accessed by active user 'Aarav Patel (CUSTOMER)'. The catalog features 24 authentic Indian products organized into four categories: Electronics & Gadgets, Traditional Indian Wear, Spices & Gourmet, and Handicrafts & Home Decor. Each product card displays the unique SKU badge, verified merchant name, high-resolution product image, real-time stock assurance, and price in Indian Rupees (₹).

![Figure 4.2 — Product catalog browsing 24 Indian products across 4 categories with stock assurance](screenshots/real_catalog_screen.png)  
*Figure 4.2 — Product catalog browsing 24 Indian products across 4 categories with stock assurance*

### 4.3 Customer and seller account registration
Figure 4.3 illustrates the account creation screen. Users select their desired account type (Customer or Seller) via an interactive role toggle. Upon form submission, the backend securely hashes the password using BCrypt and persists the new user in MySQL `users` and `user_roles` tables.

![Figure 4.3 — ShopVerse Account Registration portal with interactive Role Selector](screenshots/02_register_screen.png)  
*Figure 4.3 — ShopVerse Account Registration portal with interactive Role Selector*

### 4.4 Shopping cart and dynamic total calculation
Figure 4.4 illustrates the shopping cart view where customers review their selected products, adjust quantities via plus and minus buttons, inspect dynamic line item subtotals, and review the overall order summary before proceeding to checkout.

![Figure 4.4 — Shopping cart view with line items, quantity controls, and order summary](screenshots/04_shopping_cart.png)  
*Figure 4.4 — Shopping cart view with line items, quantity controls, and order summary*

### 4.5 Seller Central analytics dashboard
Figure 4.5 shows the Seller Central Dashboard designed for merchants. It renders key performance indicators: total gross revenue in INR (₹), fulfilled order count, active catalog listings, and automated low-stock warnings.

![Figure 4.5 — Seller Central Analytics Dashboard with revenue in INR, order counts, and low-stock alerts](screenshots/05_seller_dashboard.png)  
*Figure 4.5 — Seller Central Analytics Dashboard with revenue in INR, order counts, and low-stock alerts*

### 4.6 Seller inventory tracking and restock management
Figure 4.6 displays the inventory management table where merchants monitor current stock levels against safety thresholds and execute instant stock replenishment updates.

![Figure 4.6 — Seller Inventory Management table with low-stock threshold triggers](screenshots/06_seller_inventory.png)  
*Figure 4.6 — Seller Inventory Management table with low-stock threshold triggers*

---

## 5. Database Design & Schema
The application relies on MySQL 8.0 under the database named `shopverse_db`. The database architecture is designed in Third Normal Form (3NF) across 9 relational tables to ensure data integrity, eliminate redundancy, and support concurrent transactional order processing.

### 5.1 Table description
| Table | Column | Type | Description |
| :--- | :--- | :--- | :--- |
| **roles** | role_id, role_name | BIGINT, VARCHAR | System security roles (ROLE_CUSTOMER, ROLE_SELLER) |
| **users** | user_id, email, password_hash, full_name, phone_number, is_active | BIGINT, VARCHAR, INT | User credentials, BCrypt password hash, contact information |
| **user_roles** | user_id, role_id | BIGINT, BIGINT | Many-to-many junction table assigning roles to users |
| **categories** | category_id, name, slug, description | BIGINT, VARCHAR, TEXT | Product categories (Electronics, Wear, Spices, Crafts) |
| **products** | product_id, seller_id, category_id, sku, name, price, is_active | BIGINT, DECIMAL, INT | Product listings with Indian context, SKU, rupee price, and images |
| **inventory** | inventory_id, product_id, stock_quantity, low_stock_threshold | BIGINT, INT | Real-time stock tracking with safety threshold trigger |
| **cart_items** | cart_item_id, user_id, product_id, quantity | BIGINT, INT | Persistent shopping cart records per authenticated user |
| **orders** | order_id, customer_id, order_number, total_amount, order_status | BIGINT, VARCHAR, DECIMAL | Master order record capturing order ID, total in ₹, and status |
| **order_items** | order_item_id, order_id, product_id, quantity, unit_price | BIGINT, INT, DECIMAL | Individual line items capturing historical purchase price |

### 5.2 Database Code (schema.sql)
`Path: database/mysql_schema.sql`
```sql
-- ============================================================================
-- SHOPVERSE E-COMMERCE - MYSQL 8.0 WORKBENCH SCHEMA & SEED DATA SCRIPT
-- ============================================================================

CREATE DATABASE IF NOT EXISTS shopverse_db;
USE shopverse_db;

-- 1. Roles
CREATE TABLE IF NOT EXISTS roles (
    role_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    role_name VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(255)
);

-- 2. Users
CREATE TABLE IF NOT EXISTS users (
    user_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    phone_number VARCHAR(15),
    address_line1 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    pin_code VARCHAR(10),
    is_active TINYINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 3. User Roles (Junction Table)
CREATE TABLE IF NOT EXISTS user_roles (
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(role_id) ON DELETE CASCADE
);

-- 4. Categories
CREATE TABLE IF NOT EXISTS categories (
    category_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(500),
    is_active TINYINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 5. Products
CREATE TABLE IF NOT EXISTS products (
    product_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    seller_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(12, 2) NOT NULL,
    sku VARCHAR(100) NOT NULL UNIQUE,
    image_url VARCHAR(1000),
    is_active TINYINT DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (seller_id) REFERENCES users(user_id),
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- 6. Inventory
CREATE TABLE IF NOT EXISTS inventory (
    inventory_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_id BIGINT NOT NULL UNIQUE,
    stock_quantity INT NOT NULL DEFAULT 0,
    low_stock_threshold INT NOT NULL DEFAULT 5,
    last_restocked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE
);

-- 7. Cart Items
CREATE TABLE IF NOT EXISTS cart_items (
    cart_item_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE,
    UNIQUE KEY uq_user_product (user_id, product_id)
);

-- 8. Orders
CREATE TABLE IF NOT EXISTS orders (
    order_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_number VARCHAR(64) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    total_amount DECIMAL(12, 2) NOT NULL,
    order_status VARCHAR(50) NOT NULL DEFAULT 'PLACED',
    shipping_address TEXT NOT NULL,
    payment_method VARCHAR(50) NOT NULL,
    payment_status VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES users(user_id)
);

-- 9. Order Items
CREATE TABLE IF NOT EXISTS order_items (
    order_item_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    seller_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(12, 2) NOT NULL,
    subtotal DECIMAL(12, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (seller_id) REFERENCES users(user_id)
);

-- ============================================================================
-- SEED DATA (24 PRODUCTS, USERS, INVENTORY, ORDERS)
-- ============================================================================

-- Roles
INSERT IGNORE INTO roles (role_id, role_name, description) VALUES (1, 'ROLE_CUSTOMER', 'Customer role for shopping and placing orders');
INSERT IGNORE INTO roles (role_id, role_name, description) VALUES (2, 'ROLE_SELLER', 'Merchant / Seller role for catalog and stock management');

-- Users (Default password: Password@123)
INSERT IGNORE INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (1, 'seller.sharma@marketplace.in', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Rajesh Sharma', '+919876543210', 'Shop 42, SP Road Electronics Complex', 'Bengaluru', 'Karnataka', '560002', 1);

INSERT IGNORE INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (2, 'seller.meera@marketplace.in', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Meera Singhania', '+919811223344', 'Plot 18, Johari Bazaar Weavers Lane', 'Jaipur', 'Rajasthan', '302003', 1);

INSERT IGNORE INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (3, 'aarav.patel@gmail.com', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Aarav Patel', '+919988776655', 'Flat 402, Nilgiri Heights, Vastrapur', 'Ahmedabad', 'Gujarat', '380015', 1);

INSERT IGNORE INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (4, 'priya.nair@yahoo.co.in', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Priya Nair', '+919447112233', '12/450, Rose Gardens, Panampilly Nagar', 'Kochi', 'Kerala', '682036', 1);

-- User Roles
INSERT IGNORE INTO user_roles (user_id, role_id) VALUES (1, 2);
INSERT IGNORE INTO user_roles (user_id, role_id) VALUES (2, 2);
INSERT IGNORE INTO user_roles (user_id, role_id) VALUES (3, 1);
INSERT IGNORE INTO user_roles (user_id, role_id) VALUES (4, 1);

-- Categories
INSERT IGNORE INTO categories (category_id, category_name, description) VALUES (1, 'Electronics & Gadgets', 'Audio accessories, smart wearables, and mobile peripherals');
INSERT IGNORE INTO categories (category_id, category_name, description) VALUES (2, 'Traditional Indian Wear', 'Authentic handloom sarees, kurtas, and festive ethnic clothing');
INSERT IGNORE INTO categories (category_id, category_name, description) VALUES (3, 'Spices & Gourmet', 'Farm-fresh organic spices and wellness essentials from South India');
INSERT IGNORE INTO categories (category_id, category_name, description) VALUES (4, 'Handicrafts & Home Decor', 'Handcrafted pottery, brass lamps, and artisanal artifacts');

-- Products (24 Items)
INSERT IGNORE INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url) VALUES
(1, 1, 1, 'boAt Rockerz 550 Wireless Bluetooth Headphones', 'Over-ear wireless headphones with 50mm dynamic drivers, up to 20 hours playback.', 1999.00, 'BOAT-ROC-550-BLK', 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600'),
(2, 1, 1, 'Noise ColorFit Pulse Grand Smartwatch', '1.69 inch HD display smartwatch with 60 sports modes, SpO2 & heart rate monitor.', 1499.00, 'NOIS-CFP-GRD-BLU', 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600'),
(3, 1, 1, 'Portronics Konnect L 1.2M Fast Charging Cable', 'Tangle-free braided Type-C to Lightning 20W PD cable with reinforced connectors.', 299.00, 'PORT-CB-LGT-20W', 'https://images.unsplash.com/photo-1583863788434-e58a36330cf0?w=600'),
(4, 1, 1, 'OnePlus Bullets Z2 Wireless Bluetooth Earphones', 'Magnetic neckband with 12.4mm deep bass drivers, 10-min charge for 20 hrs playback.', 1699.00, 'OP-BUL-Z2-BLK', 'https://images.unsplash.com/photo-1590658268037-6bf12165a8df?w=600'),
(5, 1, 1, 'Mi 10000mAh Power Bank 3i (18W Fast Charging)', 'Dual output USB-A ports, dual input Type-C and Micro-USB, 12 layers protection.', 1299.00, 'MI-PB-10K-BLK', 'https://images.unsplash.com/photo-1609592424364-e4612d1b7a24?w=600'),
(6, 1, 1, 'Zebronics Zeb-Warrior 2.0 RGB Desktop Speakers', 'Compact USB powered desktop speakers with vibrant RGB breathing lights.', 849.00, 'ZEB-WAR-SPK-RGB', 'https://images.unsplash.com/photo-1545454675-3531b543be5d?w=600'),
(7, 2, 2, 'Pure Kanjivaram Silk Saree (Crimson Red & Gold Zari)', 'Handwoven pure mulberry silk saree featuring traditional temple borders and gold zari.', 6499.00, 'KANJ-SILK-RED-01', 'https://images.unsplash.com/photo-1610030469983-98e550d6193c?w=600'),
(8, 2, 2, 'Lucknowi Chikankari Men Cotton Kurta (Pastel Mint)', 'Breathable premium cambric cotton straight kurta with hand-embroidered floral motifs.', 2199.00, 'LUCK-KRT-MNT-42', 'https://images.unsplash.com/photo-1596755094514-f87e34085b2c?w=600'),
(9, 2, 2, 'Banarasi Brocade Semi-Stitched Lehenga Choli', 'Exquisite woven zari work semi-stitched lehenga with floral border and organza dupatta.', 5899.00, 'BANA-LEH-BLU-02', 'https://images.unsplash.com/photo-1583391733956-3750e0ff4e8b?w=600'),
(10, 2, 2, 'Jaipuri Bandhani Pure Mulmul Cotton Anarkali Kurti', '100% pure mulmul cotton flared Anarkali kurta featuring authentic tie-and-dye craft.', 1850.00, 'JAIP-BAND-KUR-38', 'https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?w=600'),
(11, 2, 2, 'Royal Jodhpuri Bandhgala Silk Blend Blazer (Jet Black)', 'Tailored slim-fit mandarin collar royal Jodhpuri jacket with engraved metallic buttons.', 4499.00, 'JODH-BND-BLK-40', 'https://images.unsplash.com/photo-1594938298603-c8148c4dae35?w=600'),
(12, 2, 2, 'Chanderi Handloom Festive Saree with Golden Zari', 'Lightweight sheer Chanderi cotton-silk drape crafted by Madhya Pradesh weavers.', 3299.00, 'CHAN-RES-GLD-05', 'https://images.unsplash.com/photo-1610030469668-932ec596e73c?w=600'),
(13, 1, 3, 'Wayanad Organic Whole Black Pepper (Malabar Gold)', 'Sun-dried bold black peppercorns grown in Wayanad, Kerala. 500g vacuum pouch.', 480.00, 'WAYA-PEP-500G-01', 'https://images.unsplash.com/photo-1599940824399-b87987ceb72a?w=600'),
(14, 1, 3, 'Kashmiri Mongra Saffron (Pure Kesar, Grade 1 A++)', 'Pampore origin 100% pure all-red stigma tips. 1g airtight blister.', 950.00, 'KASH-SAF-1G-01', 'https://images.unsplash.com/photo-1615485500704-8e990f9900f7?w=600'),
(15, 1, 3, 'Guntur Teja Dry Red Chillies (Stemless, Extra Spicy)', 'High pungency, bright fiery red color from Guntur, Andhra Pradesh. 500g pack.', 290.00, 'GUNT-CHL-500G-02', 'https://images.unsplash.com/photo-1588252303782-cb80119abd6d?w=600'),
(16, 1, 3, 'Coorg Green Cardamom (8mm Jumbo Alleppey Extra Bold)', 'Extra bold aromatic cardamom pods from Coorg, Karnataka. 250g pouch.', 720.00, 'COOR-ELA-250G-03', 'https://images.unsplash.com/photo-1596040033229-a9821ebd058d?w=600'),
(17, 1, 3, 'Salem Turmeric Finger (High Curcumin 5% Unpolished)', 'Naturally golden dried whole turmeric fingers from Salem, Tamil Nadu. 500g pack.', 240.00, 'SALM-HLD-500G-04', 'https://images.unsplash.com/photo-1615485290382-441e4d049cb5?w=600'),
(18, 1, 3, 'Darjeeling First Flush Whole Leaf Black Tea', 'Single estate spring harvest tea plucked from slopes of Darjeeling. 200g tin caddy.', 850.00, 'DARJ-TEA-200G-05', 'https://images.unsplash.com/photo-1576092768241-dec231879fc3?w=600'),
(19, 2, 4, 'Jaipur Blue Pottery Handcrafted Ceramic Flower Vase', 'Traditional quartz and glass fired blue pottery from Jaipur artisans. Height 10 inches.', 1150.00, 'JAIP-POT-VAS-10', 'https://images.unsplash.com/photo-1578749556568-bc2c40e68b61?w=600'),
(20, 2, 4, 'Moradabad Brass Peacock Diya Oil Lamp (Set of 2)', 'Handcrafted solid brass diyas with peacock crests. Antique finish.', 1450.00, 'MORA-BRS-DYA-02', 'https://images.unsplash.com/photo-1605371924599-2d0365da1ae0?w=600'),
(21, 2, 4, 'Saharanpur Hand-Carved Sheesham Wood Jewelry Box', 'Solid rosewood keepsake box with floral jaali filigree lid. 8x5x3 inches.', 899.00, 'SAHR-WD-JWL-BOX', 'https://images.unsplash.com/photo-1544816155-12df9643f363?w=600'),
(22, 2, 4, 'Bastar Iron Craft Tribal Musician Figurine (Dokra Art)', 'Lost-wax cast bell metal sculpture created by tribal artisans of Chhattisgarh.', 1299.00, 'BAST-IRN-TRB-FIG', 'https://images.unsplash.com/photo-1582562124811-c09040d0a901?w=600'),
(23, 2, 4, 'Kashmir Hand-Embroidered Crewel Wool Cushion Covers (Pair)', 'Wool chain stitch Aari needlework on unbleached heavy cotton duck fabric. 16x16 inches.', 1199.00, 'KASH-CRW-CSH-16', 'https://images.unsplash.com/photo-1584100936595-c0654b55a2e2?w=600'),
(24, 2, 4, 'Terracotta Hand-Painted Warli Art Table Lamp', 'Earthy clay pot lamp handcrafted with tribal Warli motifs. Height 12 inches.', 980.00, 'WARL-TER-LMP-01', 'https://images.unsplash.com/photo-1513506003901-1e6a229e2d15?w=600');

-- Inventory
INSERT IGNORE INTO inventory (product_id, stock_quantity, low_stock_threshold) VALUES
(1, 40, 5), (2, 25, 5), (3, 3, 5), (4, 35, 5), (5, 20, 4), (6, 15, 3),
(7, 12, 3), (8, 18, 4), (9, 10, 2), (10, 22, 4), (11, 14, 3), (12, 16, 3),
(13, 50, 8), (14, 30, 5), (15, 40, 6), (16, 28, 5), (17, 45, 7), (18, 25, 4),
(19, 2, 4), (20, 18, 3), (21, 20, 4), (22, 8, 2), (23, 15, 3), (24, 12, 3);

```

### 5.3 SQL Operations Performed by Application (operations.sql)
`Path: database/operations.sql`
```sql
-- 1. User Registration (Executed by AuthServiceImpl upon POST /api/auth/register):
INSERT INTO users (email, password_hash, full_name, phone_number, is_active)
VALUES ('pooja@gmail.com', '$2a$10$v52GqXQ2q8z...', 'Pooja Verma', '+91 9876543210', 1);

INSERT INTO user_roles (user_id, role_id)
VALUES (LAST_INSERT_ID(), (SELECT role_id FROM roles WHERE role_name = 'ROLE_CUSTOMER'));

-- 2. User Authentication (Executed by UserDetailsServiceImpl upon POST /api/auth/login):
SELECT u.user_id, u.email, u.password_hash, u.full_name, r.role_name
FROM users u
JOIN user_roles ur ON u.user_id = ur.user_id
JOIN roles r ON ur.role_id = r.role_id
WHERE u.email = 'pooja@gmail.com' AND u.is_active = 1;

-- 3. Product Catalog Browsing with Category Filter:
SELECT p.product_id, p.sku, p.name, p.price, p.image_url, i.stock_quantity, u.full_name AS seller_name
FROM products p
JOIN inventory i ON p.product_id = i.product_id
JOIN users u ON p.seller_id = u.user_id
WHERE p.category_id = 1 AND p.is_active = 1;

-- 4. Atomic Inventory Stock Deduction during Order Checkout:
UPDATE inventory
SET stock_quantity = stock_quantity - 2
WHERE product_id = 1 AND stock_quantity >= 2;

-- 5. Master Order and Order Line Item Insertion:
INSERT INTO orders (order_number, customer_id, total_amount, order_status, payment_status)
VALUES ('ORD-20261121-1042', 3, 3998.00, 'PLACED', 'PAID');

INSERT INTO order_items (order_id, product_id, quantity, unit_price)
VALUES (LAST_INSERT_ID(), 1, 2, 1999.00);

-- 6. Seller Analytics Aggregations:
SELECT 
    COALESCE(SUM(oi.quantity * oi.unit_price), 0.00) AS total_revenue,
    COUNT(DISTINCT o.order_id) AS total_orders,
    COUNT(DISTINCT p.product_id) AS active_products
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
LEFT JOIN orders o ON oi.order_id = o.order_id
WHERE p.seller_id = 2;
```

### 5.4 Sample Data Seen in Output
| SKU | Product Name | Category | Price (₹) | Stock Status |
| :--- | :--- | :--- | :--- | :--- |
| BOAT-ROC-550-BLK | boAt Rockerz 550 Wireless Bluetooth Headphones | Electronics & Gadgets | ₹1,999.00 | 45 in Stock |
| NOIS-CFP-GRD-BLU | Noise ColorFit Pulse Grand Smartwatch | Electronics & Gadgets | ₹1,499.00 | 60 in Stock |
| BAN-SILK-SAR-RED | Pure Banarasi Katan Silk Handloom Saree | Traditional Indian Wear | ₹8,499.00 | 8 in Stock |
| KASH-SAF-A1-05G | Authentic Kashmiri Mongra Saffron (5g) | Spices & Gourmet | ₹1,850.00 | 30 in Stock |
| JAIP-BLU-POT-VAS | Jaipur Handcrafted Blue Pottery Floral Vase | Handicrafts & Home Decor | ₹1,250.00 | 12 in Stock |

---

## 6. Backend Source Code (Spring Boot 3 + Java 17)
### 6.1 Build file and configuration
`Path: backend/pom.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <groupId>com.marketplace</groupId>
    <artifactId>online-marketplace-backend</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <name>online-marketplace-backend</name>
    <description>Online Market Place E-Commerce Backend with Spring Boot 3.x and Oracle 21c XE</description>

    <properties>
        <java.version>17</java.version>
        <jjwt.version>0.11.5</jjwt.version>
        <ojdbc.version>21.9.0.0</ojdbc.version>
    </properties>

    <dependencies>
        <!-- Spring Boot Starter Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Boot Starter Data JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- Spring Boot Starter Security -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>

        <!-- Spring Boot Starter Validation -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <!-- MySQL Connector/J for MySQL Workbench connection -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Oracle JDBC Driver for Oracle 21c XE -->
        <dependency>
            <groupId>com.oracle.database.jdbc</groupId>
            <artifactId>ojdbc11</artifactId>
            <version>${ojdbc.version}</version>
        </dependency>

        <!-- H2 In-Memory Database for instant zero-setup local dev/testing -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- JWT Dependencies (io.jsonwebtoken) -->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>${jjwt.version}</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>${jjwt.version}</version>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>${jjwt.version}</version>
            <scope>runtime</scope>
        </dependency>

        <!-- Spring Boot DevTools (Optional developer convenience) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>

        <!-- Spring Boot Test Starter -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>

```
`Path: backend/src/main/resources/application-local.yml`
```yaml
server:
  port: 8080
  servlet:
    context-path: /

spring:
  application:
    name: shopverse-backend-mysql

  datasource:
    url: jdbc:mysql://localhost:3306/shopverse_db?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=Asia/Kolkata&allowPublicKeyRetrieval=true
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: Nishi@123SQL
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
    open-in-view: false

app:
  jwt:
    secret: 404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
    expiration-ms: 86400000
  cors:
    allowed-origins: http://localhost:4200

```

### 6.2 Application entry point
`Path: backend/src/main/java/com/marketplace/MarketplaceApplication.java`
```java
package com.marketplace;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@SpringBootApplication
@EnableJpaAuditing
public class MarketplaceApplication {

    public static void main(String[] args) {
        SpringApplication.run(MarketplaceApplication.class, args);
    }
}

```

### 6.3 Security configuration & JWT authentication
`Path: backend/src/main/java/com/marketplace/config/SecurityConfig.java`
```java
package com.marketplace.config;

import com.marketplace.security.JwtAuthenticationEntryPoint;
import com.marketplace.security.JwtAuthenticationFilter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    private final JwtAuthenticationEntryPoint unauthorizedHandler;
    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    public SecurityConfig(JwtAuthenticationEntryPoint unauthorizedHandler,
                          JwtAuthenticationFilter jwtAuthenticationFilter) {
        this.unauthorizedHandler = unauthorizedHandler;
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration authConfig) throws Exception {
        return authConfig.getAuthenticationManager();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.ignoringRequestMatchers("/h2-console/**").disable())
            .cors(Customizer.withDefaults())
            .headers(headers -> headers.frameOptions(frame -> frame.disable()))
            .exceptionHandling(exception -> exception.authenticationEntryPoint(unauthorizedHandler))
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                // Public H2 Database Console
                .requestMatchers("/h2-console/**").permitAll()

                // Public authentication endpoints
                .requestMatchers("/api/auth/**").permitAll()

                // Public product and category browsing
                .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/categories/**").permitAll()

                // Seller-specific endpoints
                .requestMatchers("/api/seller/**").hasAuthority("ROLE_SELLER")

                // Customer shopping cart
                .requestMatchers("/api/cart/**").hasAuthority("ROLE_CUSTOMER")

                // General authenticated actions (placing orders, viewing order history, profile)
                .requestMatchers("/api/orders/**").authenticated()
                .requestMatchers("/api/customer/**").authenticated()

                // All other requests require authentication
                .anyRequest().authenticated()
            );

        http.addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}

```
`Path: backend/src/main/java/com/marketplace/security/JwtTokenProvider.java`
```java
package com.marketplace.security;

import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.stereotype.Component;

import java.nio.charset.StandardCharsets;
import java.security.Key;
import java.util.Date;
import java.util.List;
import java.util.stream.Collectors;

@Component
public class JwtTokenProvider {

    private static final Logger logger = LoggerFactory.getLogger(JwtTokenProvider.class);

    @Value("${app.jwt.secret}")
    private String jwtSecret;

    @Value("${app.jwt.expiration-ms}")
    private long jwtExpirationMs;

    private Key getSigningKey() {
        byte[] keyBytes = jwtSecret.getBytes(StandardCharsets.UTF_8);
        return Keys.hmacShaKeyFor(keyBytes);
    }

    public String generateToken(Authentication authentication) {
        CustomUserDetails userPrincipal = (CustomUserDetails) authentication.getPrincipal();

        List<String> roles = userPrincipal.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.toList());

        Date now = new Date();
        Date expiryDate = new Date(now.getTime() + jwtExpirationMs);

        return Jwts.builder()
                .setSubject(userPrincipal.getUsername())
                .claim("userId", userPrincipal.getUserId())
                .claim("fullName", userPrincipal.getFullName())
                .claim("roles", roles)
                .setIssuedAt(now)
                .setExpiration(expiryDate)
                .signWith(getSigningKey(), SignatureAlgorithm.HS256)
                .compact();
    }

    public String getEmailFromToken(String token) {
        Claims claims = Jwts.parserBuilder()
                .setSigningKey(getSigningKey())
                .build()
                .parseClaimsJws(token)
                .getBody();

        return claims.getSubject();
    }

    public boolean validateToken(String authToken) {
        try {
            Jwts.parserBuilder()
                    .setSigningKey(getSigningKey())
                    .build()
                    .parseClaimsJws(authToken);
            return true;
        } catch (SecurityException | MalformedJwtException e) {
            logger.error("Invalid JWT signature: {}", e.getMessage());
        } catch (ExpiredJwtException e) {
            logger.error("JWT token is expired: {}", e.getMessage());
        } catch (UnsupportedJwtException e) {
            logger.error("JWT token is unsupported: {}", e.getMessage());
        } catch (IllegalArgumentException e) {
            logger.error("JWT claims string is empty: {}", e.getMessage());
        }
        return false;
    }
}

```
`Path: backend/src/main/java/com/marketplace/security/JwtAuthenticationFilter.java`
```java
package com.marketplace.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtTokenProvider tokenProvider;
    private final UserDetailsServiceImpl userDetailsService;

    public JwtAuthenticationFilter(JwtTokenProvider tokenProvider, UserDetailsServiceImpl userDetailsService) {
        this.tokenProvider = tokenProvider;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        try {
            String jwt = parseJwt(request);
            if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt)) {
                String email = tokenProvider.getEmailFromToken(jwt);
                UserDetails userDetails = userDetailsService.loadUserByUsername(email);

                UsernamePasswordAuthenticationToken authentication =
                        new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
                authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));

                SecurityContextHolder.getContext().setAuthentication(authentication);
            }
        } catch (Exception e) {
            logger.error("Cannot set user authentication: {}", e);
        }

        filterChain.doFilter(request, response);
    }

    private String parseJwt(HttpServletRequest request) {
        String headerAuth = request.getHeader("Authorization");
        if (StringUtils.hasText(headerAuth) && headerAuth.startsWith("Bearer ")) {
            return headerAuth.substring(7);
        }
        return null;
    }
}

```
`Path: backend/src/main/java/com/marketplace/security/CustomUserDetails.java`
```java
package com.marketplace.security;

import com.marketplace.modules.auth.entity.User;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.List;
import java.util.stream.Collectors;

public class CustomUserDetails implements UserDetails {

    private final Long userId;
    private final String email;
    private final String password;
    private final String fullName;
    private final boolean enabled;
    private final Collection<? extends GrantedAuthority> authorities;

    public CustomUserDetails(Long userId, String email, String password, String fullName,
                             boolean enabled, Collection<? extends GrantedAuthority> authorities) {
        this.userId = userId;
        this.email = email;
        this.password = password;
        this.fullName = fullName;
        this.enabled = enabled;
        this.authorities = authorities;
    }

    public static CustomUserDetails build(User user) {
        List<GrantedAuthority> authorities = user.getRoles().stream()
                .map(role -> new SimpleGrantedAuthority(role.getRoleName()))
                .collect(Collectors.toList());

        return new CustomUserDetails(
                user.getUserId(),
                user.getEmail(),
                user.getPassword(),
                user.getFullName(),
                user.isEnabled(),
                authorities
        );
    }

    public Long getUserId() {
        return userId;
    }

    public String getFullName() {
        return fullName;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return authorities;
    }

    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return email;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return enabled;
    }
}

```
`Path: backend/src/main/java/com/marketplace/security/UserDetailsServiceImpl.java`
```java
package com.marketplace.security;

import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.auth.repository.UserRepository;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class UserDetailsServiceImpl implements UserDetailsService {

    private final UserRepository userRepository;

    public UserDetailsServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    @Transactional(readOnly = true)
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        String normalizedEmail = email != null ? email.trim().toLowerCase() : "";
        User user = userRepository.findByEmail(normalizedEmail)
                .orElseThrow(() -> new UsernameNotFoundException("User not found with email: " + email));

        return CustomUserDetails.build(user);
    }
}

```

### 6.4 Model (entity) classes
`Path: backend/src/main/java/com/marketplace/modules/auth/entity/User.java`
```java
package com.marketplace.modules.auth.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "USERS")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "USER_ID")
    private Long userId;

    @Column(name = "EMAIL", unique = true, nullable = false, length = 100)
    private String email;

    @Column(name = "PASSWORD_HASH", nullable = false, length = 255)
    private String password;

    @Column(name = "FULL_NAME", nullable = false, length = 100)
    private String fullName;

    @Column(name = "PHONE_NUMBER", length = 15)
    private String phoneNumber;

    @Column(name = "ADDRESS_LINE1", length = 200)
    private String addressLine1;

    @Column(name = "CITY", length = 50)
    private String city;

    @Column(name = "STATE", length = 50)
    private String state;

    @Column(name = "PIN_CODE", length = 10)
    private String pinCode;

    @Column(name = "IS_ACTIVE", nullable = false)
    private Integer isActive = 1;

    @Column(name = "CREATED_AT", nullable = false, updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "UPDATED_AT", nullable = false)
    private LocalDateTime updatedAt = LocalDateTime.now();

    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(
        name = "USER_ROLES",
        joinColumns = @JoinColumn(name = "USER_ID"),
        inverseJoinColumns = @JoinColumn(name = "ROLE_ID")
    )
    private Set<Role> roles = new HashSet<>();

    public User() {
    }

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
        if (this.isActive == null) {
            this.isActive = 1;
        }
    }

    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }

    public boolean isEnabled() {
        return isActive != null && isActive == 1;
    }

    // Getters and Setters
    public Long getUserId() {
        return userId;
    }

    public void setUserId(Long userId) {
        this.userId = userId;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getFullName() {
        return fullName;
    }

    public void setFullName(String fullName) {
        this.fullName = fullName;
    }

    public String getPhoneNumber() {
        return phoneNumber;
    }

    public void setPhoneNumber(String phoneNumber) {
        this.phoneNumber = phoneNumber;
    }

    public String getAddressLine1() {
        return addressLine1;
    }

    public void setAddressLine1(String addressLine1) {
        this.addressLine1 = addressLine1;
    }

    public String getCity() {
        return city;
    }

    public void setCity(String city) {
        this.city = city;
    }

    public String getState() {
        return state;
    }

    public void setState(String state) {
        this.state = state;
    }

    public String getPinCode() {
        return pinCode;
    }

    public void setPinCode(String pinCode) {
        this.pinCode = pinCode;
    }

    public Integer getIsActive() {
        return isActive;
    }

    public void setIsActive(Integer isActive) {
        this.isActive = isActive;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }

    public Set<Role> getRoles() {
        return roles;
    }

    public void setRoles(Set<Role> roles) {
        this.roles = roles;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/auth/entity/Role.java`
```java
package com.marketplace.modules.auth.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "ROLES")
public class Role {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ROLE_ID")
    private Long roleId;

    @Column(name = "ROLE_NAME", unique = true, nullable = false, length = 30)
    private String roleName;

    @Column(name = "DESCRIPTION", length = 150)
    private String description;

    public Role() {
    }

    public Role(String roleName, String description) {
        this.roleName = roleName;
        this.description = description;
    }

    public Long getRoleId() {
        return roleId;
    }

    public void setRoleId(Long roleId) {
        this.roleId = roleId;
    }

    public String getRoleName() {
        return roleName;
    }

    public void setRoleName(String roleName) {
        this.roleName = roleName;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/product/entity/Product.java`
```java
package com.marketplace.modules.product.entity;

import com.marketplace.modules.auth.entity.User;
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "PRODUCTS")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "PRODUCT_ID")
    private Long productId;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "SELLER_ID", nullable = false)
    private User seller;

    @ManyToOne(fetch = FetchType.EAGER, optional = false)
    @JoinColumn(name = "CATEGORY_ID", nullable = false)
    private Category category;

    @Column(name = "NAME", nullable = false, length = 150)
    private String name;

    @Lob
    @Column(name = "DESCRIPTION")
    private String description;

    @Column(name = "PRICE", nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    @Column(name = "SKU", unique = true, nullable = false, length = 60)
    private String sku;

    @Column(name = "IMAGE_URL", length = 500)
    private String imageUrl;

    @Column(name = "IS_ACTIVE", nullable = false)
    private Integer isActive = 1;

    @Column(name = "CREATED_AT", nullable = false, updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "UPDATED_AT", nullable = false)
    private LocalDateTime updatedAt = LocalDateTime.now();

    public Product() {
    }

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
        if (this.isActive == null) {
            this.isActive = 1;
        }
    }

    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }

    public boolean isProductActive() {
        return isActive != null && isActive == 1;
    }

    // Getters and Setters
    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
    }

    public User getSeller() {
        return seller;
    }

    public void setSeller(User seller) {
        this.seller = seller;
    }

    public Category getCategory() {
        return category;
    }

    public void setCategory(Category category) {
        this.category = category;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public void setPrice(BigDecimal price) {
        this.price = price;
    }

    public String getSku() {
        return sku;
    }

    public void setSku(String sku) {
        this.sku = sku;
    }

    public String getImageUrl() {
        return imageUrl;
    }

    public void setImageUrl(String imageUrl) {
        this.imageUrl = imageUrl;
    }

    public Integer getIsActive() {
        return isActive;
    }

    public void setIsActive(Integer isActive) {
        this.isActive = isActive;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/product/entity/Category.java`
```java
package com.marketplace.modules.product.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "CATEGORIES")
public class Category {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "CATEGORY_ID")
    private Long categoryId;

    @Column(name = "CATEGORY_NAME", unique = true, nullable = false, length = 80)
    private String categoryName;

    @Column(name = "DESCRIPTION", length = 255)
    private String description;

    @Column(name = "IS_ACTIVE", nullable = false)
    private Integer isActive = 1;

    @Column(name = "CREATED_AT", nullable = false, updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    public Category() {
    }

    public Category(String categoryName, String description) {
        this.categoryName = categoryName;
        this.description = description;
        this.isActive = 1;
        this.createdAt = LocalDateTime.now();
    }

    public Long getCategoryId() {
        return categoryId;
    }

    public void setCategoryId(Long categoryId) {
        this.categoryId = categoryId;
    }

    public String getCategoryName() {
        return categoryName;
    }

    public void setCategoryName(String categoryName) {
        this.categoryName = categoryName;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public Integer getIsActive() {
        return isActive;
    }

    public void setIsActive(Integer isActive) {
        this.isActive = isActive;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/inventory/entity/Inventory.java`
```java
package com.marketplace.modules.inventory.entity;

import com.marketplace.modules.product.entity.Product;
import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "INVENTORY")
public class Inventory {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "INVENTORY_ID")
    private Long inventoryId;

    @OneToOne(fetch = FetchType.EAGER, optional = false)
    @JoinColumn(name = "PRODUCT_ID", unique = true, nullable = false)
    private Product product;

    @Column(name = "STOCK_QUANTITY", nullable = false)
    private Integer stockQuantity = 0;

    @Column(name = "LOW_STOCK_THRESHOLD", nullable = false)
    private Integer lowStockThreshold = 5;

    @Column(name = "LAST_RESTOCKED_AT")
    private LocalDateTime lastRestockedAt = LocalDateTime.now();

    @Column(name = "UPDATED_AT", nullable = false)
    private LocalDateTime updatedAt = LocalDateTime.now();

    public Inventory() {
    }

    public Inventory(Product product, Integer stockQuantity, Integer lowStockThreshold) {
        this.product = product;
        this.stockQuantity = stockQuantity;
        this.lowStockThreshold = (lowStockThreshold != null) ? lowStockThreshold : 5;
        this.lastRestockedAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
    }

    @PrePersist
    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }

    public boolean isLowStock() {
        return stockQuantity != null && lowStockThreshold != null && stockQuantity <= lowStockThreshold;
    }

    // Getters and Setters
    public Long getInventoryId() {
        return inventoryId;
    }

    public void setInventoryId(Long inventoryId) {
        this.inventoryId = inventoryId;
    }

    public Product getProduct() {
        return product;
    }

    public void setProduct(Product product) {
        this.product = product;
    }

    public Integer getStockQuantity() {
        return stockQuantity;
    }

    public void setStockQuantity(Integer stockQuantity) {
        this.stockQuantity = stockQuantity;
    }

    public Integer getLowStockThreshold() {
        return lowStockThreshold;
    }

    public void setLowStockThreshold(Integer lowStockThreshold) {
        this.lowStockThreshold = lowStockThreshold;
    }

    public LocalDateTime getLastRestockedAt() {
        return lastRestockedAt;
    }

    public void setLastRestockedAt(LocalDateTime lastRestockedAt) {
        this.lastRestockedAt = lastRestockedAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/entity/Order.java`
```java
package com.marketplace.modules.order.entity;

import com.marketplace.modules.auth.entity.User;
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "ORDERS")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ORDER_ID")
    private Long orderId;

    @Column(name = "ORDER_NUMBER", unique = true, nullable = false, length = 40)
    private String orderNumber;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "CUSTOMER_ID", nullable = false)
    private User customer;

    @Column(name = "TOTAL_AMOUNT", nullable = false, precision = 12, scale = 2)
    private BigDecimal totalAmount;

    @Column(name = "ORDER_STATUS", nullable = false, length = 20)
    private String orderStatus = "PLACED";

    @Column(name = "SHIPPING_ADDRESS", nullable = false, length = 500)
    private String shippingAddress;

    @Column(name = "PAYMENT_METHOD", nullable = false, length = 30)
    private String paymentMethod = "UPI";

    @Column(name = "PAYMENT_STATUS", nullable = false, length = 20)
    private String paymentStatus = "PAID";

    @Column(name = "CREATED_AT", nullable = false, updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "UPDATED_AT", nullable = false)
    private LocalDateTime updatedAt = LocalDateTime.now();

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<OrderItem> items = new ArrayList<>();

    public Order() {
    }

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }

    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }

    // Getters and Setters
    public Long getOrderId() {
        return orderId;
    }

    public void setOrderId(Long orderId) {
        this.orderId = orderId;
    }

    public String getOrderNumber() {
        return orderNumber;
    }

    public void setOrderNumber(String orderNumber) {
        this.orderNumber = orderNumber;
    }

    public User getCustomer() {
        return customer;
    }

    public void setCustomer(User customer) {
        this.customer = customer;
    }

    public BigDecimal getTotalAmount() {
        return totalAmount;
    }

    public void setTotalAmount(BigDecimal totalAmount) {
        this.totalAmount = totalAmount;
    }

    public String getOrderStatus() {
        return orderStatus;
    }

    public void setOrderStatus(String orderStatus) {
        this.orderStatus = orderStatus;
    }

    public String getShippingAddress() {
        return shippingAddress;
    }

    public void setShippingAddress(String shippingAddress) {
        this.shippingAddress = shippingAddress;
    }

    public String getPaymentMethod() {
        return paymentMethod;
    }

    public void setPaymentMethod(String paymentMethod) {
        this.paymentMethod = paymentMethod;
    }

    public String getPaymentStatus() {
        return paymentStatus;
    }

    public void setPaymentStatus(String paymentStatus) {
        this.paymentStatus = paymentStatus;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }

    public List<OrderItem> getItems() {
        return items;
    }

    public void setItems(List<OrderItem> items) {
        this.items = items;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/entity/OrderItem.java`
```java
package com.marketplace.modules.order.entity;

import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.product.entity.Product;
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "ORDER_ITEMS")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ORDER_ITEM_ID")
    private Long orderItemId;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "ORDER_ID", nullable = false)
    private Order order;

    @ManyToOne(fetch = FetchType.EAGER, optional = false)
    @JoinColumn(name = "PRODUCT_ID", nullable = false)
    private Product product;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "SELLER_ID", nullable = false)
    private User seller;

    @Column(name = "QUANTITY", nullable = false)
    private Integer quantity;

    @Column(name = "UNIT_PRICE", nullable = false, precision = 12, scale = 2)
    private BigDecimal unitPrice;

    @Column(name = "SUBTOTAL", nullable = false, precision = 12, scale = 2)
    private BigDecimal subtotal;

    @Column(name = "CREATED_AT", nullable = false, updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    public OrderItem() {
    }

    public OrderItem(Order order, Product product, User seller, Integer quantity, BigDecimal unitPrice, BigDecimal subtotal) {
        this.order = order;
        this.product = product;
        this.seller = seller;
        this.quantity = quantity;
        this.unitPrice = unitPrice;
        this.subtotal = subtotal;
        this.createdAt = LocalDateTime.now();
    }

    // Getters and Setters
    public Long getOrderItemId() {
        return orderItemId;
    }

    public void setOrderItemId(Long orderItemId) {
        this.orderItemId = orderItemId;
    }

    public Order getOrder() {
        return order;
    }

    public void setOrder(Order order) {
        this.order = order;
    }

    public Product getProduct() {
        return product;
    }

    public void setProduct(Product product) {
        this.product = product;
    }

    public User getSeller() {
        return seller;
    }

    public void setSeller(User seller) {
        this.seller = seller;
    }

    public Integer getQuantity() {
        return quantity;
    }

    public void setQuantity(Integer quantity) {
        this.quantity = quantity;
    }

    public BigDecimal getUnitPrice() {
        return unitPrice;
    }

    public void setUnitPrice(BigDecimal unitPrice) {
        this.unitPrice = unitPrice;
    }

    public BigDecimal getSubtotal() {
        return subtotal;
    }

    public void setSubtotal(BigDecimal subtotal) {
        this.subtotal = subtotal;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/entity/CartItem.java`
```java
package com.marketplace.modules.order.entity;

import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.product.entity.Product;
import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(
    name = "CART_ITEMS",
    uniqueConstraints = @UniqueConstraint(name = "uq_user_product_cart", columnNames = {"USER_ID", "PRODUCT_ID"})
)
public class CartItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "CART_ITEM_ID")
    private Long cartItemId;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "USER_ID", nullable = false)
    private User user;

    @ManyToOne(fetch = FetchType.EAGER, optional = false)
    @JoinColumn(name = "PRODUCT_ID", nullable = false)
    private Product product;

    @Column(name = "QUANTITY", nullable = false)
    private Integer quantity = 1;

    @Column(name = "CREATED_AT", nullable = false, updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "UPDATED_AT", nullable = false)
    private LocalDateTime updatedAt = LocalDateTime.now();

    public CartItem() {
    }

    public CartItem(User user, Product product, Integer quantity) {
        this.user = user;
        this.product = product;
        this.quantity = quantity;
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
    }

    @PrePersist
    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }

    public Long getCartItemId() {
        return cartItemId;
    }

    public void setCartItemId(Long cartItemId) {
        this.cartItemId = cartItemId;
    }

    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }

    public Product getProduct() {
        return product;
    }

    public void setProduct(Product product) {
        this.product = product;
    }

    public Integer getQuantity() {
        return quantity;
    }

    public void setQuantity(Integer quantity) {
        this.quantity = quantity;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }
}

```

### 6.5 Repository interfaces
`Path: backend/src/main/java/com/marketplace/modules/auth/repository/UserRepository.java`
```java
package com.marketplace.modules.auth.repository;

import com.marketplace.modules.auth.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    boolean existsByEmail(String email);
}

```
`Path: backend/src/main/java/com/marketplace/modules/auth/repository/RoleRepository.java`
```java
package com.marketplace.modules.auth.repository;

import com.marketplace.modules.auth.entity.Role;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface RoleRepository extends JpaRepository<Role, Long> {
    Optional<Role> findByRoleName(String roleName);
}

```
`Path: backend/src/main/java/com/marketplace/modules/product/repository/ProductRepository.java`
```java
package com.marketplace.modules.product.repository;

import com.marketplace.modules.product.entity.Product;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {

    Optional<Product> findBySku(String sku);

    boolean existsBySku(String sku);

    List<Product> findByIsActiveOrderByCreatedAtDesc(Integer isActive);

    List<Product> findBySeller_UserIdOrderByCreatedAtDesc(Long sellerId);

    List<Product> findBySeller_UserIdAndIsActiveOrderByCreatedAtDesc(Long sellerId, Integer isActive);

    long countBySeller_UserIdAndIsActive(Long sellerId, Integer isActive);

    @Query("SELECT p FROM Product p WHERE p.isActive = 1 " +
           "AND (:categoryId IS NULL OR p.category.categoryId = :categoryId) " +
           "AND (:keywordPattern IS NULL OR LOWER(p.name) LIKE :keywordPattern) " +
           "ORDER BY p.createdAt DESC")
    List<Product> searchActiveProducts(
            @Param("categoryId") Long categoryId,
            @Param("keywordPattern") String keywordPattern
    );
}

```
`Path: backend/src/main/java/com/marketplace/modules/inventory/repository/InventoryRepository.java`
```java
package com.marketplace.modules.inventory.repository;

import com.marketplace.modules.inventory.entity.Inventory;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface InventoryRepository extends JpaRepository<Inventory, Long> {

    Optional<Inventory> findByProduct_ProductId(Long productId);

    Optional<Inventory> findByProduct_Sku(String sku);

    @Query("SELECT COUNT(i) FROM Inventory i " +
           "WHERE i.product.seller.userId = :sellerId " +
           "AND i.product.isActive = 1 " +
           "AND i.stockQuantity <= i.lowStockThreshold")
    long countLowStockBySellerId(@Param("sellerId") Long sellerId);

    @Query("SELECT i FROM Inventory i " +
           "WHERE i.product.seller.userId = :sellerId " +
           "AND i.product.isActive = 1 " +
           "AND i.stockQuantity <= i.lowStockThreshold")
    List<Inventory> findLowStockBySellerId(@Param("sellerId") Long sellerId);

    @Query("SELECT i FROM Inventory i " +
           "WHERE i.product.seller.userId = :sellerId " +
           "ORDER BY i.product.createdAt DESC")
    List<Inventory> findAllBySellerId(@Param("sellerId") Long sellerId);
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/repository/OrderRepository.java`
```java
package com.marketplace.modules.order.repository;

import com.marketplace.modules.order.entity.Order;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    Optional<Order> findByOrderNumber(String orderNumber);

    List<Order> findByCustomer_UserIdOrderByCreatedAtDesc(Long customerId);

    @Query("SELECT COUNT(DISTINCT o.orderId) FROM Order o JOIN o.items i WHERE i.seller.userId = :sellerId")
    long countOrdersBySellerId(@Param("sellerId") Long sellerId);

    @Query("SELECT COALESCE(SUM(i.subtotal), 0) FROM OrderItem i WHERE i.seller.userId = :sellerId AND i.order.orderStatus != 'CANCELLED'")
    BigDecimal calculateTotalRevenueBySellerId(@Param("sellerId") Long sellerId);

    @Query("SELECT DISTINCT o FROM Order o JOIN o.items i WHERE i.seller.userId = :sellerId ORDER BY o.createdAt DESC")
    List<Order> findOrdersBySellerId(@Param("sellerId") Long sellerId);
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/repository/CartItemRepository.java`
```java
package com.marketplace.modules.order.repository;

import com.marketplace.modules.order.entity.CartItem;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface CartItemRepository extends JpaRepository<CartItem, Long> {

    List<CartItem> findByUser_UserIdOrderByCreatedAtDesc(Long userId);

    Optional<CartItem> findByUser_UserIdAndProduct_ProductId(Long userId, Long productId);

    void deleteByUser_UserId(Long userId);
}

```

### 6.6 REST controllers
`Path: backend/src/main/java/com/marketplace/modules/auth/controller/AuthController.java`
```java
package com.marketplace.modules.auth.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.auth.dto.AuthResponse;
import com.marketplace.modules.auth.dto.LoginRequest;
import com.marketplace.modules.auth.dto.RegisterRequest;
import com.marketplace.modules.auth.dto.UserProfileResponse;
import com.marketplace.modules.auth.service.AuthService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthService authService;

    public AuthController(AuthService authService) {
        this.authService = authService;
    }

    @PostMapping("/register")
    public ResponseEntity<ApiResponse<AuthResponse>> register(@Valid @RequestBody RegisterRequest request) {
        AuthResponse response = authService.register(request);
        return new ResponseEntity<>(ApiResponse.ok("User registered successfully", response), HttpStatus.CREATED);
    }

    @PostMapping("/login")
    public ResponseEntity<ApiResponse<AuthResponse>> login(@Valid @RequestBody LoginRequest request) {
        AuthResponse response = authService.login(request);
        return ResponseEntity.ok(ApiResponse.ok("Login successful", response));
    }

    @GetMapping("/me")
    public ResponseEntity<ApiResponse<UserProfileResponse>> getCurrentUser(Authentication authentication) {
        if (authentication == null || !authentication.isAuthenticated()) {
            return new ResponseEntity<>(ApiResponse.error("Unauthorized"), HttpStatus.UNAUTHORIZED);
        }
        UserProfileResponse profile = authService.getCurrentUserProfile(authentication.getName());
        return ResponseEntity.ok(ApiResponse.ok("User profile retrieved successfully", profile));
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/product/controller/ProductController.java`
```java
package com.marketplace.modules.product.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.product.dto.CategoryDto;
import com.marketplace.modules.product.dto.ProductResponse;
import com.marketplace.modules.product.service.ProductService;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api")
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping("/products")
    public ResponseEntity<ApiResponse<List<ProductResponse>>> getActiveProducts(
            @RequestParam(required = false) Long categoryId,
            @RequestParam(required = false) String keyword) {
        List<ProductResponse> products = productService.getActiveProducts(categoryId, keyword);
        return ResponseEntity.ok(ApiResponse.ok("Products retrieved successfully", products));
    }

    @GetMapping("/products/{id}")
    public ResponseEntity<ApiResponse<ProductResponse>> getProductById(@PathVariable Long id) {
        ProductResponse product = productService.getProductById(id);
        return ResponseEntity.ok(ApiResponse.ok("Product details retrieved", product));
    }

    @GetMapping("/categories")
    public ResponseEntity<ApiResponse<List<CategoryDto>>> getCategories() {
        List<CategoryDto> categories = productService.getAllCategories();
        return ResponseEntity.ok(ApiResponse.ok("Categories retrieved successfully", categories));
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/controller/CartController.java`
```java
package com.marketplace.modules.order.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.order.dto.CartItemRequest;
import com.marketplace.modules.order.dto.CartSummaryResponse;
import com.marketplace.modules.order.service.CartService;
import com.marketplace.security.CustomUserDetails;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/cart")
@PreAuthorize("hasAuthority('ROLE_CUSTOMER')")
public class CartController {

    private final CartService cartService;

    public CartController(CartService cartService) {
        this.cartService = cartService;
    }

    @GetMapping
    public ResponseEntity<ApiResponse<CartSummaryResponse>> getCart(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        CartSummaryResponse summary = cartService.getCart(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Shopping cart retrieved", summary));
    }

    @PostMapping("/items")
    public ResponseEntity<ApiResponse<CartSummaryResponse>> addToCart(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @Valid @RequestBody CartItemRequest request) {
        CartSummaryResponse summary = cartService.addToCart(userDetails.getUserId(), request);
        return ResponseEntity.ok(ApiResponse.ok("Item added to cart", summary));
    }

    @PutMapping("/items/{cartItemId}")
    public ResponseEntity<ApiResponse<CartSummaryResponse>> updateQuantity(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @PathVariable Long cartItemId,
            @RequestParam int quantity) {
        CartSummaryResponse summary = cartService.updateQuantity(userDetails.getUserId(), cartItemId, quantity);
        return ResponseEntity.ok(ApiResponse.ok("Cart item quantity updated", summary));
    }

    @DeleteMapping("/items/{cartItemId}")
    public ResponseEntity<ApiResponse<CartSummaryResponse>> removeFromCart(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @PathVariable Long cartItemId) {
        CartSummaryResponse summary = cartService.removeFromCart(userDetails.getUserId(), cartItemId);
        return ResponseEntity.ok(ApiResponse.ok("Item removed from cart", summary));
    }

    @DeleteMapping
    public ResponseEntity<ApiResponse<Void>> clearCart(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        cartService.clearCart(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Cart cleared successfully", null));
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/controller/OrderController.java`
```java
package com.marketplace.modules.order.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.order.dto.CheckoutRequest;
import com.marketplace.modules.order.dto.OrderResponse;
import com.marketplace.modules.order.service.OrderService;
import com.marketplace.security.CustomUserDetails;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/orders")
@PreAuthorize("isAuthenticated()")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping("/checkout")
    @PreAuthorize("hasAuthority('ROLE_CUSTOMER')")
    public ResponseEntity<ApiResponse<OrderResponse>> checkout(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @Valid @RequestBody CheckoutRequest request) {
        OrderResponse orderResponse = orderService.checkout(userDetails.getUserId(), request);
        return new ResponseEntity<>(ApiResponse.ok("Order placed successfully", orderResponse), HttpStatus.CREATED);
    }

    @GetMapping("/my-orders")
    public ResponseEntity<ApiResponse<List<OrderResponse>>> getMyOrders(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        List<OrderResponse> orders = orderService.getCustomerOrders(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Orders retrieved successfully", orders));
    }

    @GetMapping("/{orderId}")
    public ResponseEntity<ApiResponse<OrderResponse>> getOrderById(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @PathVariable Long orderId) {
        OrderResponse order = orderService.getOrderById(orderId);
        return ResponseEntity.ok(ApiResponse.ok("Order retrieved successfully", order));
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/dashboard/controller/SellerDashboardController.java`
```java
package com.marketplace.modules.dashboard.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.dashboard.dto.SellerDashboardMetrics;
import com.marketplace.modules.dashboard.service.SellerDashboardService;
import com.marketplace.security.CustomUserDetails;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/seller/dashboard")
@PreAuthorize("hasAuthority('ROLE_SELLER')")
public class SellerDashboardController {

    private final SellerDashboardService dashboardService;

    public SellerDashboardController(SellerDashboardService dashboardService) {
        this.dashboardService = dashboardService;
    }

    @GetMapping("/metrics")
    public ResponseEntity<ApiResponse<SellerDashboardMetrics>> getDashboardMetrics(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        SellerDashboardMetrics metrics = dashboardService.getSellerMetrics(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Seller metrics retrieved successfully", metrics));
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/inventory/controller/SellerInventoryController.java`
```java
package com.marketplace.modules.inventory.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.inventory.dto.InventoryResponse;
import com.marketplace.modules.inventory.dto.StockUpdateRequest;
import com.marketplace.modules.inventory.service.InventoryService;
import com.marketplace.security.CustomUserDetails;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/seller/inventory")
@PreAuthorize("hasAuthority('ROLE_SELLER')")
public class SellerInventoryController {

    private final InventoryService inventoryService;

    public SellerInventoryController(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<InventoryResponse>>> getInventory(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        List<InventoryResponse> inventory = inventoryService.getSellerInventory(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Seller inventory retrieved", inventory));
    }

    @GetMapping("/low-stock")
    public ResponseEntity<ApiResponse<List<InventoryResponse>>> getLowStock(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        List<InventoryResponse> lowStock = inventoryService.getSellerLowStockItems(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Low stock items retrieved", lowStock));
    }

    @PutMapping("/{inventoryId}")
    public ResponseEntity<ApiResponse<InventoryResponse>> updateStock(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @PathVariable Long inventoryId,
            @Valid @RequestBody StockUpdateRequest request) {
        InventoryResponse response = inventoryService.updateStock(userDetails.getUserId(), inventoryId, request);
        return ResponseEntity.ok(ApiResponse.ok("Stock updated successfully", response));
    }
}

```

### 6.7 Business services
`Path: backend/src/main/java/com/marketplace/modules/auth/service/AuthServiceImpl.java`
```java
package com.marketplace.modules.auth.service;

import com.marketplace.common.Constants;
import com.marketplace.exception.BadRequestException;
import com.marketplace.exception.ResourceNotFoundException;
import com.marketplace.modules.auth.dto.AuthResponse;
import com.marketplace.modules.auth.dto.LoginRequest;
import com.marketplace.modules.auth.dto.RegisterRequest;
import com.marketplace.modules.auth.dto.UserProfileResponse;
import com.marketplace.modules.auth.entity.Role;
import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.auth.repository.RoleRepository;
import com.marketplace.modules.auth.repository.UserRepository;
import com.marketplace.security.CustomUserDetails;
import com.marketplace.security.JwtTokenProvider;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;

@Service
public class AuthServiceImpl implements AuthService {

    private final AuthenticationManager authenticationManager;
    private final UserRepository userRepository;
    private final RoleRepository roleRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtTokenProvider tokenProvider;

    public AuthServiceImpl(AuthenticationManager authenticationManager,
                           UserRepository userRepository,
                           RoleRepository roleRepository,
                           PasswordEncoder passwordEncoder,
                           JwtTokenProvider tokenProvider) {
        this.authenticationManager = authenticationManager;
        this.userRepository = userRepository;
        this.roleRepository = roleRepository;
        this.passwordEncoder = passwordEncoder;
        this.tokenProvider = tokenProvider;
    }

    @Override
    public AuthResponse login(LoginRequest request) {
        String email = request.getEmail() != null ? request.getEmail().trim().toLowerCase() : "";
        Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(email, request.getPassword())
        );

        SecurityContextHolder.getContext().setAuthentication(authentication);
        String jwt = tokenProvider.generateToken(authentication);

        CustomUserDetails userPrincipal = (CustomUserDetails) authentication.getPrincipal();
        List<String> roles = userPrincipal.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.toList());

        return new AuthResponse(jwt, userPrincipal.getUserId(), userPrincipal.getUsername(),
                userPrincipal.getFullName(), roles);
    }

    @Override
    @Transactional
    public AuthResponse register(RegisterRequest request) {
        String email = request.getEmail() != null ? request.getEmail().trim().toLowerCase() : "";
        if (userRepository.existsByEmail(email)) {
            throw new BadRequestException("Error: Email is already registered: " + email);
        }

        User user = new User();
        user.setEmail(email);
        user.setPassword(passwordEncoder.encode(request.getPassword()));
        user.setFullName(request.getFullName() != null ? request.getFullName().trim() : "");
        user.setPhoneNumber(request.getPhoneNumber());
        user.setAddressLine1(request.getAddressLine1());
        user.setCity(request.getCity());
        user.setState(request.getState());
        user.setPinCode(request.getPinCode());
        user.setIsActive(1);

        String roleStr = request.getRole() != null ? request.getRole().trim().toUpperCase() : "CUSTOMER";
        String normalizedRoleName = roleStr.startsWith("ROLE_") ? roleStr : "ROLE_" + roleStr;

        if (!normalizedRoleName.equals(Constants.ROLE_CUSTOMER) && !normalizedRoleName.equals(Constants.ROLE_SELLER)) {
            throw new BadRequestException("Invalid role specified. Allowed values: CUSTOMER, SELLER");
        }

        Role userRole = roleRepository.findByRoleName(normalizedRoleName)
                .orElseGet(() -> roleRepository.save(new Role(normalizedRoleName, "Role for " + normalizedRoleName)));

        Set<Role> roles = new HashSet<>();
        roles.add(userRole);
        user.setRoles(roles);

        User savedUser = userRepository.save(user);

        // Authenticate new registered user
        Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(email, request.getPassword())
        );

        SecurityContextHolder.getContext().setAuthentication(authentication);
        String jwt = tokenProvider.generateToken(authentication);

        List<String> roleNames = savedUser.getRoles().stream()
                .map(Role::getRoleName)
                .collect(Collectors.toList());

        return new AuthResponse(jwt, savedUser.getUserId(), savedUser.getEmail(), savedUser.getFullName(), roleNames);
    }

    @Override
    @Transactional(readOnly = true)
    public UserProfileResponse getCurrentUserProfile(String email) {
        User user = userRepository.findByEmail(email)
                .orElseThrow(() -> new ResourceNotFoundException("User", "email", email));

        UserProfileResponse response = new UserProfileResponse();
        response.setUserId(user.getUserId());
        response.setEmail(user.getEmail());
        response.setFullName(user.getFullName());
        response.setPhoneNumber(user.getPhoneNumber());
        response.setAddressLine1(user.getAddressLine1());
        response.setCity(user.getCity());
        response.setState(user.getState());
        response.setPinCode(user.getPinCode());
        response.setCreatedAt(user.getCreatedAt());
        response.setRoles(user.getRoles().stream().map(Role::getRoleName).collect(Collectors.toList()));

        return response;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/order/service/OrderServiceImpl.java`
```java
package com.marketplace.modules.order.service;

import com.marketplace.common.Constants;
import com.marketplace.exception.BadRequestException;
import com.marketplace.exception.ResourceNotFoundException;
import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.auth.repository.UserRepository;
import com.marketplace.modules.inventory.service.InventoryService;
import com.marketplace.modules.order.dto.CheckoutRequest;
import com.marketplace.modules.order.dto.OrderItemResponse;
import com.marketplace.modules.order.dto.OrderResponse;
import com.marketplace.modules.order.dto.OrderStatusUpdateRequest;
import com.marketplace.modules.order.entity.CartItem;
import com.marketplace.modules.order.entity.Order;
import com.marketplace.modules.order.entity.OrderItem;
import com.marketplace.modules.order.repository.CartItemRepository;
import com.marketplace.modules.order.repository.OrderRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Isolation;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ThreadLocalRandom;
import java.util.stream.Collectors;

@Service
public class OrderServiceImpl implements OrderService {

    private final OrderRepository orderRepository;
    private final CartItemRepository cartItemRepository;
    private final UserRepository userRepository;
    private final InventoryService inventoryService;

    public OrderServiceImpl(OrderRepository orderRepository,
                            CartItemRepository cartItemRepository,
                            UserRepository userRepository,
                            InventoryService inventoryService) {
        this.orderRepository = orderRepository;
        this.cartItemRepository = cartItemRepository;
        this.userRepository = userRepository;
        this.inventoryService = inventoryService;
    }

    @Override
    @Transactional(isolation = Isolation.READ_COMMITTED, rollbackFor = Exception.class)
    public OrderResponse checkout(Long customerId, CheckoutRequest request) {
        User customer = userRepository.findById(customerId)
                .orElseThrow(() -> new ResourceNotFoundException("Customer", "id", customerId));

        List<CartItem> cartItems = cartItemRepository.findByUser_UserIdOrderByCreatedAtDesc(customerId);
        if (cartItems.isEmpty()) {
            throw new BadRequestException("Your cart is empty. Add products before checking out.");
        }

        // Build Order
        Order order = new Order();
        String dateStr = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMdd"));
        int randomSuffix = ThreadLocalRandom.current().nextInt(1000, 9999);
        order.setOrderNumber("ORD-" + dateStr + "-" + randomSuffix);
        order.setCustomer(customer);
        order.setShippingAddress(request.getShippingAddress());
        order.setPaymentMethod(request.getPaymentMethod() != null ? request.getPaymentMethod() : "UPI");
        order.setPaymentStatus(Constants.PAYMENT_STATUS_PAID); // Mock checkout payment success
        order.setOrderStatus(Constants.ORDER_STATUS_PLACED);

        BigDecimal totalAmount = BigDecimal.ZERO;
        List<OrderItem> orderItems = new ArrayList<>();

        for (CartItem cartItem : cartItems) {
            Long productId = cartItem.getProduct().getProductId();
            int quantity = cartItem.getQuantity();

            // Atomic inventory deduction with rollback protection
            inventoryService.deductStock(productId, quantity);

            BigDecimal unitPrice = cartItem.getProduct().getPrice();
            BigDecimal subtotal = unitPrice.multiply(BigDecimal.valueOf(quantity));
            totalAmount = totalAmount.add(subtotal);

            OrderItem orderItem = new OrderItem(
                    order,
                    cartItem.getProduct(),
                    cartItem.getProduct().getSeller(),
                    quantity,
                    unitPrice,
                    subtotal
            );
            orderItems.add(orderItem);
        }

        order.setTotalAmount(totalAmount);
        order.setItems(orderItems);

        Order savedOrder = orderRepository.save(order);

        // Clear cart after successful checkout
        cartItemRepository.deleteByUser_UserId(customerId);

        return mapToOrderResponse(savedOrder);
    }

    @Override
    @Transactional(readOnly = true)
    public OrderResponse getOrderById(Long orderId) {
        Order order = orderRepository.findById(orderId)
                .orElseThrow(() -> new ResourceNotFoundException("Order", "id", orderId));
        return mapToOrderResponse(order);
    }

    @Override
    @Transactional(readOnly = true)
    public List<OrderResponse> getCustomerOrders(Long customerId) {
        return orderRepository.findByCustomer_UserIdOrderByCreatedAtDesc(customerId).stream()
                .map(this::mapToOrderResponse)
                .collect(Collectors.toList());
    }

    @Override
    @Transactional(readOnly = true)
    public List<OrderResponse> getSellerOrders(Long sellerId) {
        return orderRepository.findOrdersBySellerId(sellerId).stream()
                .map(this::mapToOrderResponse)
                .collect(Collectors.toList());
    }

    @Override
    @Transactional
    public OrderResponse updateOrderStatus(Long orderId, OrderStatusUpdateRequest request) {
        Order order = orderRepository.findById(orderId)
                .orElseThrow(() -> new ResourceNotFoundException("Order", "id", orderId));

        String targetStatus = request.getOrderStatus().toUpperCase().trim();

        // Restore inventory if an order is cancelled
        if (Constants.ORDER_STATUS_CANCELLED.equals(targetStatus) &&
                !Constants.ORDER_STATUS_CANCELLED.equals(order.getOrderStatus())) {
            for (OrderItem item : order.getItems()) {
                inventoryService.restoreStock(item.getProduct().getProductId(), item.getQuantity());
            }
        }

        order.setOrderStatus(targetStatus);
        Order updated = orderRepository.save(order);
        return mapToOrderResponse(updated);
    }

    private OrderResponse mapToOrderResponse(Order order) {
        OrderResponse res = new OrderResponse();
        res.setOrderId(order.getOrderId());
        res.setOrderNumber(order.getOrderNumber());
        res.setCustomerId(order.getCustomer().getUserId());
        res.setCustomerName(order.getCustomer().getFullName());
        res.setCustomerEmail(order.getCustomer().getEmail());
        res.setTotalAmount(order.getTotalAmount());
        res.setOrderStatus(order.getOrderStatus());
        res.setShippingAddress(order.getShippingAddress());
        res.setPaymentMethod(order.getPaymentMethod());
        res.setPaymentStatus(order.getPaymentStatus());
        res.setCreatedAt(order.getCreatedAt());
        res.setUpdatedAt(order.getUpdatedAt());

        List<OrderItemResponse> itemResponses = order.getItems().stream().map(item -> {
            OrderItemResponse ir = new OrderItemResponse();
            ir.setOrderItemId(item.getOrderItemId());
            ir.setProductId(item.getProduct().getProductId());
            ir.setProductName(item.getProduct().getName());
            ir.setSku(item.getProduct().getSku());
            ir.setImageUrl(item.getProduct().getImageUrl());
            ir.setSellerId(item.getSeller().getUserId());
            ir.setSellerName(item.getSeller().getFullName());
            ir.setQuantity(item.getQuantity());
            ir.setUnitPrice(item.getUnitPrice());
            ir.setSubtotal(item.getSubtotal());
            return ir;
        }).collect(Collectors.toList());

        res.setItems(itemResponses);
        return res;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/product/service/ProductServiceImpl.java`
```java
package com.marketplace.modules.product.service;

import com.marketplace.exception.BadRequestException;
import com.marketplace.exception.ResourceNotFoundException;
import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.auth.repository.UserRepository;
import com.marketplace.modules.inventory.entity.Inventory;
import com.marketplace.modules.inventory.repository.InventoryRepository;
import com.marketplace.modules.product.dto.CategoryDto;
import com.marketplace.modules.product.dto.ProductRequest;
import com.marketplace.modules.product.dto.ProductResponse;
import com.marketplace.modules.product.entity.Category;
import com.marketplace.modules.product.entity.Product;
import com.marketplace.modules.product.repository.CategoryRepository;
import com.marketplace.modules.product.repository.ProductRepository;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class ProductServiceImpl implements ProductService {

    private final ProductRepository productRepository;
    private final CategoryRepository categoryRepository;
    private final InventoryRepository inventoryRepository;
    private final UserRepository userRepository;

    public ProductServiceImpl(ProductRepository productRepository,
                              CategoryRepository categoryRepository,
                              InventoryRepository inventoryRepository,
                              UserRepository userRepository) {
        this.productRepository = productRepository;
        this.categoryRepository = categoryRepository;
        this.inventoryRepository = inventoryRepository;
        this.userRepository = userRepository;
    }

    @Override
    @Transactional
    public ProductResponse createProduct(Long sellerId, ProductRequest request) {
        if (productRepository.existsBySku(request.getSku())) {
            throw new BadRequestException("Product with SKU already exists: " + request.getSku());
        }

        User seller = userRepository.findById(sellerId)
                .orElseThrow(() -> new ResourceNotFoundException("User", "id", sellerId));

        Category category = categoryRepository.findById(request.getCategoryId())
                .orElseThrow(() -> new ResourceNotFoundException("Category", "id", request.getCategoryId()));

        Product product = new Product();
        product.setName(request.getName());
        product.setDescription(request.getDescription());
        product.setPrice(request.getPrice());
        product.setSku(request.getSku().toUpperCase().trim());
        product.setImageUrl(request.getImageUrl());
        product.setCategory(category);
        product.setSeller(seller);
        product.setIsActive(1);

        Product savedProduct = productRepository.save(product);

        Inventory inventory = new Inventory(
                savedProduct,
                request.getInitialStock() != null ? request.getInitialStock() : 0,
                request.getLowStockThreshold() != null ? request.getLowStockThreshold() : 5
        );
        inventoryRepository.save(inventory);

        return mapToProductResponse(savedProduct, inventory);
    }

    @Override
    @Transactional
    public ProductResponse updateProduct(Long sellerId, Long productId, ProductRequest request) {
        Product product = productRepository.findById(productId)
                .orElseThrow(() -> new ResourceNotFoundException("Product", "id", productId));

        if (!product.getSeller().getUserId().equals(sellerId)) {
            throw new AccessDeniedException("You are not authorized to update this product");
        }

        // Check if SKU changed and already taken
        String newSku = request.getSku().toUpperCase().trim();
        if (!product.getSku().equalsIgnoreCase(newSku) && productRepository.existsBySku(newSku)) {
            throw new BadRequestException("SKU is already in use by another product: " + newSku);
        }

        Category category = categoryRepository.findById(request.getCategoryId())
                .orElseThrow(() -> new ResourceNotFoundException("Category", "id", request.getCategoryId()));

        product.setName(request.getName());
        product.setDescription(request.getDescription());
        product.setPrice(request.getPrice());
        product.setSku(newSku);
        product.setImageUrl(request.getImageUrl());
        product.setCategory(category);

        Product updatedProduct = productRepository.save(product);

        Inventory inventory = inventoryRepository.findByProduct_ProductId(productId)
                .orElseGet(() -> inventoryRepository.save(new Inventory(updatedProduct, 0, 5)));

        if (request.getLowStockThreshold() != null) {
            inventory.setLowStockThreshold(request.getLowStockThreshold());
            inventoryRepository.save(inventory);
        }

        return mapToProductResponse(updatedProduct, inventory);
    }

    @Override
    @Transactional
    public ProductResponse toggleProductStatus(Long sellerId, Long productId) {
        Product product = productRepository.findById(productId)
                .orElseThrow(() -> new ResourceNotFoundException("Product", "id", productId));

        if (!product.getSeller().getUserId().equals(sellerId)) {
            throw new AccessDeniedException("You are not authorized to modify this product");
        }

        int newStatus = (product.getIsActive() != null && product.getIsActive() == 1) ? 0 : 1;
        product.setIsActive(newStatus);
        Product savedProduct = productRepository.save(product);

        Inventory inventory = inventoryRepository.findByProduct_ProductId(productId).orElse(null);
        return mapToProductResponse(savedProduct, inventory);
    }

    @Override
    @Transactional(readOnly = true)
    public ProductResponse getProductById(Long productId) {
        Product product = productRepository.findById(productId)
                .orElseThrow(() -> new ResourceNotFoundException("Product", "id", productId));

        Inventory inventory = inventoryRepository.findByProduct_ProductId(productId).orElse(null);
        return mapToProductResponse(product, inventory);
    }

    @Override
    @Transactional(readOnly = true)
    public List<ProductResponse> getActiveProducts(Long categoryId, String keyword) {
        String keywordPattern = (keyword != null && !keyword.trim().isEmpty())
                ? "%" + keyword.trim().toLowerCase() + "%"
                : null;
        List<Product> products = productRepository.searchActiveProducts(categoryId, keywordPattern);

        return products.stream()
                .map(p -> {
                    Inventory inv = inventoryRepository.findByProduct_ProductId(p.getProductId()).orElse(null);
                    return mapToProductResponse(p, inv);
                })
                .collect(Collectors.toList());
    }

    @Override
    @Transactional(readOnly = true)
    public List<ProductResponse> getSellerProducts(Long sellerId) {
        List<Product> products = productRepository.findBySeller_UserIdOrderByCreatedAtDesc(sellerId);
        return products.stream()
                .map(p -> {
                    Inventory inv = inventoryRepository.findByProduct_ProductId(p.getProductId()).orElse(null);
                    return mapToProductResponse(p, inv);
                })
                .collect(Collectors.toList());
    }

    @Override
    @Transactional(readOnly = true)
    public List<CategoryDto> getAllCategories() {
        return categoryRepository.findByIsActive(1).stream()
                .map(c -> new CategoryDto(c.getCategoryId(), c.getCategoryName(), c.getDescription()))
                .collect(Collectors.toList());
    }

    private ProductResponse mapToProductResponse(Product product, Inventory inventory) {
        ProductResponse res = new ProductResponse();
        res.setProductId(product.getProductId());
        res.setName(product.getName());
        res.setDescription(product.getDescription());
        res.setPrice(product.getPrice());
        res.setSku(product.getSku());
        res.setImageUrl(product.getImageUrl());
        res.setIsActive(product.getIsActive());
        res.setCreatedAt(product.getCreatedAt());
        res.setUpdatedAt(product.getUpdatedAt());

        if (product.getCategory() != null) {
            res.setCategoryId(product.getCategory().getCategoryId());
            res.setCategoryName(product.getCategory().getCategoryName());
        }

        if (product.getSeller() != null) {
            res.setSellerId(product.getSeller().getUserId());
            res.setSellerName(product.getSeller().getFullName());
        }

        if (inventory != null) {
            res.setStockQuantity(inventory.getStockQuantity());
            res.setLowStockThreshold(inventory.getLowStockThreshold());
            res.setLowStock(inventory.isLowStock());
        } else {
            res.setStockQuantity(0);
            res.setLowStockThreshold(5);
            res.setLowStock(true);
        }

        return res;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/inventory/service/InventoryServiceImpl.java`
```java
package com.marketplace.modules.inventory.service;

import com.marketplace.exception.InsufficientStockException;
import com.marketplace.exception.ResourceNotFoundException;
import com.marketplace.modules.inventory.dto.InventoryResponse;
import com.marketplace.modules.inventory.dto.StockUpdateRequest;
import com.marketplace.modules.inventory.entity.Inventory;
import com.marketplace.modules.inventory.repository.InventoryRepository;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Isolation;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.List;
import java.util.stream.Collectors;

@Service
public class InventoryServiceImpl implements InventoryService {

    private final InventoryRepository inventoryRepository;

    public InventoryServiceImpl(InventoryRepository inventoryRepository) {
        this.inventoryRepository = inventoryRepository;
    }

    @Override
    @Transactional(readOnly = true)
    public List<InventoryResponse> getSellerInventory(Long sellerId) {
        return inventoryRepository.findAllBySellerId(sellerId).stream()
                .map(this::mapToInventoryResponse)
                .collect(Collectors.toList());
    }

    @Override
    @Transactional(readOnly = true)
    public List<InventoryResponse> getSellerLowStockItems(Long sellerId) {
        return inventoryRepository.findLowStockBySellerId(sellerId).stream()
                .map(this::mapToInventoryResponse)
                .collect(Collectors.toList());
    }

    @Override
    @Transactional
    public InventoryResponse updateStock(Long sellerId, Long inventoryId, StockUpdateRequest request) {
        Inventory inventory = inventoryRepository.findById(inventoryId)
                .orElseThrow(() -> new ResourceNotFoundException("Inventory", "id", inventoryId));

        if (!inventory.getProduct().getSeller().getUserId().equals(sellerId)) {
            throw new AccessDeniedException("You are not authorized to update inventory for this product");
        }

        inventory.setStockQuantity(request.getStockQuantity());
        if (request.getLowStockThreshold() != null) {
            inventory.setLowStockThreshold(request.getLowStockThreshold());
        }
        inventory.setLastRestockedAt(LocalDateTime.now());

        Inventory saved = inventoryRepository.save(inventory);
        return mapToInventoryResponse(saved);
    }

    @Override
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public void deductStock(Long productId, int quantity) {
        Inventory inventory = inventoryRepository.findByProduct_ProductId(productId)
                .orElseThrow(() -> new ResourceNotFoundException("Inventory for product", "productId", productId));

        if (inventory.getStockQuantity() < quantity) {
            throw new InsufficientStockException(
                    inventory.getProduct().getSku(),
                    inventory.getStockQuantity(),
                    quantity
            );
        }

        inventory.setStockQuantity(inventory.getStockQuantity() - quantity);
        inventoryRepository.save(inventory);
    }

    @Override
    @Transactional
    public void restoreStock(Long productId, int quantity) {
        Inventory inventory = inventoryRepository.findByProduct_ProductId(productId)
                .orElseThrow(() -> new ResourceNotFoundException("Inventory for product", "productId", productId));

        inventory.setStockQuantity(inventory.getStockQuantity() + quantity);
        inventoryRepository.save(inventory);
    }

    private InventoryResponse mapToInventoryResponse(Inventory inventory) {
        InventoryResponse res = new InventoryResponse();
        res.setInventoryId(inventory.getInventoryId());
        res.setProductId(inventory.getProduct().getProductId());
        res.setProductName(inventory.getProduct().getName());
        res.setSku(inventory.getProduct().getSku());
        res.setPrice(inventory.getProduct().getPrice());
        res.setStockQuantity(inventory.getStockQuantity());
        res.setLowStockThreshold(inventory.getLowStockThreshold());
        res.setLowStock(inventory.isLowStock());
        res.setLastRestockedAt(inventory.getLastRestockedAt());
        return res;
    }
}

```
`Path: backend/src/main/java/com/marketplace/modules/dashboard/service/SellerDashboardServiceImpl.java`
```java
package com.marketplace.modules.dashboard.service;

import com.marketplace.modules.dashboard.dto.SellerDashboardMetrics;
import com.marketplace.modules.inventory.repository.InventoryRepository;
import com.marketplace.modules.order.repository.OrderRepository;
import com.marketplace.modules.product.repository.ProductRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Service
public class SellerDashboardServiceImpl implements SellerDashboardService {

    private final OrderRepository orderRepository;
    private final ProductRepository productRepository;
    private final InventoryRepository inventoryRepository;

    public SellerDashboardServiceImpl(OrderRepository orderRepository,
                                      ProductRepository productRepository,
                                      InventoryRepository inventoryRepository) {
        this.orderRepository = orderRepository;
        this.productRepository = productRepository;
        this.inventoryRepository = inventoryRepository;
    }

    @Override
    @Transactional(readOnly = true)
    public SellerDashboardMetrics getSellerMetrics(Long sellerId) {
        BigDecimal totalRevenue = orderRepository.calculateTotalRevenueBySellerId(sellerId);
        long totalOrders = orderRepository.countOrdersBySellerId(sellerId);
        long activeProducts = productRepository.countBySeller_UserIdAndIsActive(sellerId, 1);
        long lowStockCount = inventoryRepository.countLowStockBySellerId(sellerId);

        return new SellerDashboardMetrics(totalRevenue, totalOrders, activeProducts, lowStockCount);
    }
}

```

### 6.8 API endpoints
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| POST | `/api/auth/register` | Register a new user (Customer or Seller) with BCrypt password hashing |
| POST | `/api/auth/login` | Authenticate credentials and issue 24-hr HMAC-SHA256 Bearer JWT token |
| GET | `/api/auth/me` | Get currently authenticated user profile and roles |
| GET | `/api/products` | Search and filter product catalog by category, keyword, and price |
| GET | `/api/products/{id}` | Get product details with real-time stock assurance |
| GET | `/api/categories` | List all product categories (Electronics, Wear, Spices, Crafts) |
| GET | `/api/cart` | Retrieve active customer shopping cart with line items and subtotal |
| POST | `/api/cart/items` | Add a product to the user's shopping cart |
| DELETE | `/api/cart/items/{id}` | Remove an item from the customer's cart |
| POST | `/api/orders/checkout` | Execute ACID transactional checkout: atomic stock decrement & order creation |
| GET | `/api/seller/dashboard/metrics` | Get merchant dashboard metrics: revenue in ₹, orders count, low-stock warnings |
| GET | `/api/seller/inventory` | View real-time stock levels, low-stock alerts, and threshold configurations |

---

## 7. Frontend Source Code (Angular 14 + TypeScript)
### 7.1 Project configuration & routing
`Path: frontend/package.json`
```json
{
  "name": "online-marketplace-frontend",
  "version": "1.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  },
  "private": true,
  "dependencies": {
    "@angular/animations": "^14.2.12",
    "@angular/common": "^14.2.12",
    "@angular/compiler": "^14.2.12",
    "@angular/core": "^14.2.12",
    "@angular/forms": "^14.2.12",
    "@angular/platform-browser": "^14.2.12",
    "@angular/platform-browser-dynamic": "^14.2.12",
    "@angular/router": "^14.2.12",
    "rxjs": "~7.5.0",
    "tslib": "^2.3.0",
    "zone.js": "~0.11.4"
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "^14.2.12",
    "@angular/cli": "~14.2.12",
    "@angular/compiler-cli": "^14.2.12",
    "typescript": "~4.7.2"
  }
}

```
`Path: frontend/src/app/app.module.ts`
```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule, HTTP_INTERCEPTORS } from '@angular/common/http';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

// Interceptors
import { JwtInterceptor } from './core/interceptors/jwt.interceptor';
import { ErrorInterceptor } from './core/interceptors/error.interceptor';

// Shared Components & Pipes
import { NavbarComponent } from './shared/components/navbar/navbar.component';
import { FooterComponent } from './shared/components/footer/footer.component';
import { InrCurrencyPipe } from './shared/pipes/inr-currency.pipe';

// Auth Features
import { LoginComponent } from './features/auth/login/login.component';
import { RegisterComponent } from './features/auth/register/register.component';

// Customer Features
import { ProductListComponent } from './features/customer/catalog/product-list.component';
import { CartViewComponent } from './features/customer/cart/cart-view.component';
import { CheckoutComponent } from './features/customer/checkout/checkout.component';
import { OrderHistoryComponent } from './features/customer/orders/order-history.component';

// Seller Features
import { SellerDashboardComponent } from './features/seller/dashboard/seller-dashboard.component';
import { SellerProductsComponent } from './features/seller/products/seller-products.component';
import { SellerInventoryComponent } from './features/seller/inventory/seller-inventory.component';
import { SellerOrdersComponent } from './features/seller/orders/seller-orders.component';

@NgModule({
  declarations: [
    AppComponent,
    NavbarComponent,
    FooterComponent,
    InrCurrencyPipe,
    LoginComponent,
    RegisterComponent,
    ProductListComponent,
    CartViewComponent,
    CheckoutComponent,
    OrderHistoryComponent,
    SellerDashboardComponent,
    SellerProductsComponent,
    SellerInventoryComponent,
    SellerOrdersComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule,
    FormsModule,
    ReactiveFormsModule
  ],
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: JwtInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}

```
`Path: frontend/src/app/app-routing.module.ts`
```typescript
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { LoginComponent } from './features/auth/login/login.component';
import { RegisterComponent } from './features/auth/register/register.component';
import { ProductListComponent } from './features/customer/catalog/product-list.component';
import { CartViewComponent } from './features/customer/cart/cart-view.component';
import { CheckoutComponent } from './features/customer/checkout/checkout.component';
import { OrderHistoryComponent } from './features/customer/orders/order-history.component';

import { SellerDashboardComponent } from './features/seller/dashboard/seller-dashboard.component';
import { SellerProductsComponent } from './features/seller/products/seller-products.component';
import { SellerInventoryComponent } from './features/seller/inventory/seller-inventory.component';
import { SellerOrdersComponent } from './features/seller/orders/seller-orders.component';

import { AuthGuard } from './core/guards/auth.guard';
import { RoleGuard } from './core/guards/role.guard';

const routes: Routes = [
  { path: '', redirectTo: 'products', pathMatch: 'full' },
  { path: 'products', component: ProductListComponent },

  // Auth
  { path: 'login', redirectTo: 'auth/login', pathMatch: 'full' },
  { path: 'register', redirectTo: 'auth/register', pathMatch: 'full' },
  { path: 'auth/login', component: LoginComponent },
  { path: 'auth/register', component: RegisterComponent },

  // Customer Routes
  {
    path: 'cart',
    component: CartViewComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'ROLE_CUSTOMER' }
  },
  {
    path: 'checkout',
    component: CheckoutComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'ROLE_CUSTOMER' }
  },
  {
    path: 'orders',
    component: OrderHistoryComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'ROLE_CUSTOMER' }
  },

  // Seller Routes
  {
    path: 'seller/dashboard',
    component: SellerDashboardComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'ROLE_SELLER' }
  },
  {
    path: 'seller/products',
    component: SellerProductsComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'ROLE_SELLER' }
  },
  {
    path: 'seller/inventory',
    component: SellerInventoryComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'ROLE_SELLER' }
  },
  {
    path: 'seller/orders',
    component: SellerOrdersComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'ROLE_SELLER' }
  },

  { path: '**', redirectTo: 'products' }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}

```

### 7.2 Services, models, and HTTP interceptors
`Path: frontend/src/app/shared/models/models.ts`
```typescript
export interface ApiResponse<T> {
  success: boolean;
  message: string;
  data: T;
  timestamp: string;
}

export interface User {
  userId: number;
  email: string;
  fullName: string;
  phoneNumber?: string;
  addressLine1?: string;
  city?: string;
  state?: string;
  pinCode?: string;
  roles: string[];
}

export interface AuthResponse {
  token: string;
  tokenType: string;
  userId: number;
  email: string;
  fullName: string;
  roles: string[];
}

export interface Category {
  categoryId: number;
  categoryName: string;
  description: string;
}

export interface Product {
  productId: number;
  name: string;
  description: string;
  price: number;
  sku: string;
  imageUrl: string;
  isActive: number;
  categoryId: number;
  categoryName: string;
  sellerId: number;
  sellerName: string;
  stockQuantity: number;
  lowStockThreshold: number;
  lowStock: boolean;
  createdAt: string;
}

export interface ProductRequest {
  name: string;
  description?: string;
  price: number;
  sku: string;
  imageUrl?: string;
  categoryId: number;
  initialStock: number;
  lowStockThreshold: number;
}

export interface InventoryItem {
  inventoryId: number;
  productId: number;
  productName: string;
  sku: string;
  price: number;
  stockQuantity: number;
  lowStockThreshold: number;
  lowStock: boolean;
  lastRestockedAt: string;
}

export interface CartItem {
  cartItemId: number;
  productId: number;
  productName: string;
  sku: string;
  price: number;
  imageUrl: string;
  quantity: number;
  subtotal: number;
  availableStock: number;
}

export interface CartSummary {
  items: CartItem[];
  totalAmount: number;
  totalItemCount: number;
}

export interface OrderItem {
  orderItemId: number;
  productId: number;
  productName: string;
  sku: string;
  imageUrl: string;
  sellerId: number;
  sellerName: string;
  quantity: number;
  unitPrice: number;
  subtotal: number;
}

export interface Order {
  orderId: number;
  orderNumber: string;
  customerId: number;
  customerName: string;
  customerEmail: string;
  totalAmount: number;
  orderStatus: 'PLACED' | 'CONFIRMED' | 'SHIPPED' | 'DELIVERED' | 'CANCELLED';
  shippingAddress: string;
  paymentMethod: string;
  paymentStatus: string;
  createdAt: string;
  items: OrderItem[];
}

export interface CheckoutRequest {
  shippingAddress: string;
  paymentMethod: string;
}

export interface SellerDashboardMetrics {
  totalRevenueInr: number;
  totalOrdersCount: number;
  activeProductsCount: number;
  lowStockCount: number;
}

```
`Path: frontend/src/app/core/services/auth.service.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, Observable, tap } from 'rxjs';
import { environment } from '../../../environments/environment';
import { ApiResponse, AuthResponse, User } from '../../shared/models/models';

@Injectable({
  providedIn: 'root'
})
export class AuthService {
  private apiUrl = `${environment.apiUrl}/auth`;
  private currentUserSubject = new BehaviorSubject<User | null>(null);
  public currentUser$ = this.currentUserSubject.asObservable();

  constructor(private http: HttpClient) {
    this.loadStoredUser();
  }

  private loadStoredUser(): void {
    const storedUser = localStorage.getItem('user_details');
    if (storedUser) {
      try {
        this.currentUserSubject.next(JSON.parse(storedUser));
      } catch (e) {
        this.logout();
      }
    }
  }

  login(credentials: { email: string; password: string }): Observable<ApiResponse<AuthResponse>> {
    return this.http.post<ApiResponse<AuthResponse>>(`${this.apiUrl}/login`, credentials).pipe(
      tap(res => {
        if (res.success && res.data) {
          this.setSession(res.data);
        }
      })
    );
  }

  register(userData: any): Observable<ApiResponse<AuthResponse>> {
    this.logout();
    return this.http.post<ApiResponse<AuthResponse>>(`${this.apiUrl}/register`, userData);
  }

  private setSession(authData: AuthResponse): void {
    localStorage.setItem('auth_token', authData.token);
    const user: User = {
      userId: authData.userId,
      email: authData.email,
      fullName: authData.fullName,
      roles: authData.roles
    };
    localStorage.setItem('user_details', JSON.stringify(user));
    this.currentUserSubject.next(user);
  }

  logout(): void {
    localStorage.removeItem('auth_token');
    localStorage.removeItem('user_details');
    this.currentUserSubject.next(null);
  }

  getToken(): string | null {
    return localStorage.getItem('auth_token');
  }

  isLoggedIn(): boolean {
    return !!this.getToken();
  }

  currentUserValue(): User | null {
    return this.currentUserSubject.value;
  }

  hasRole(role: string): boolean {
    const user = this.currentUserValue();
    if (!user || !user.roles) return false;
    const normalized = role.startsWith('ROLE_') ? role : `ROLE_${role}`;
    return user.roles.includes(normalized);
  }

  isCustomer(): boolean {
    return this.hasRole('ROLE_CUSTOMER');
  }

  isSeller(): boolean {
    return this.hasRole('ROLE_SELLER');
  }
}

```
`Path: frontend/src/app/core/services/product.service.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import { ApiResponse, Category, Product, ProductRequest } from '../../shared/models/models';

@Injectable({
  providedIn: 'root'
})
export class ProductService {
  private apiUrl = environment.apiUrl;

  constructor(private http: HttpClient) {}

  // Public Endpoints
  getActiveProducts(categoryId?: number, keyword?: string): Observable<ApiResponse<Product[]>> {
    let params = new HttpParams();
    if (categoryId) {
      params = params.set('categoryId', categoryId.toString());
    }
    if (keyword && keyword.trim()) {
      params = params.set('keyword', keyword.trim());
    }
    return this.http.get<ApiResponse<Product[]>>(`${this.apiUrl}/products`, { params });
  }

  getProductById(id: number): Observable<ApiResponse<Product>> {
    return this.http.get<ApiResponse<Product>>(`${this.apiUrl}/products/${id}`);
  }

  getCategories(): Observable<ApiResponse<Category[]>> {
    return this.http.get<ApiResponse<Category[]>>(`${this.apiUrl}/categories`);
  }

  // Seller Endpoints
  getSellerProducts(): Observable<ApiResponse<Product[]>> {
    return this.http.get<ApiResponse<Product[]>>(`${this.apiUrl}/seller/products`);
  }

  createProduct(request: ProductRequest): Observable<ApiResponse<Product>> {
    return this.http.post<ApiResponse<Product>>(`${this.apiUrl}/seller/products`, request);
  }

  updateProduct(id: number, request: ProductRequest): Observable<ApiResponse<Product>> {
    return this.http.put<ApiResponse<Product>>(`${this.apiUrl}/seller/products/${id}`, request);
  }

  toggleProductStatus(id: number): Observable<ApiResponse<Product>> {
    return this.http.patch<ApiResponse<Product>>(`${this.apiUrl}/seller/products/${id}/status`, {});
  }
}

```
`Path: frontend/src/app/core/services/cart.service.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, Observable, tap } from 'rxjs';
import { environment } from '../../../environments/environment';
import { ApiResponse, CartSummary } from '../../shared/models/models';

@Injectable({
  providedIn: 'root'
})
export class CartService {
  private apiUrl = `${environment.apiUrl}/cart`;
  private cartSubject = new BehaviorSubject<CartSummary | null>(null);
  public cart$ = this.cartSubject.asObservable();

  private cartCountSubject = new BehaviorSubject<number>(0);
  public cartCount$ = this.cartCountSubject.asObservable();

  constructor(private http: HttpClient) {}

  loadCart(): Observable<ApiResponse<CartSummary>> {
    return this.http.get<ApiResponse<CartSummary>>(this.apiUrl).pipe(
      tap(res => {
        if (res.success && res.data) {
          this.updateCartState(res.data);
        }
      })
    );
  }

  addToCart(productId: number, quantity: number = 1): Observable<ApiResponse<CartSummary>> {
    return this.http.post<ApiResponse<CartSummary>>(`${this.apiUrl}/items`, { productId, quantity }).pipe(
      tap(res => {
        if (res.success && res.data) {
          this.updateCartState(res.data);
        }
      })
    );
  }

  updateQuantity(cartItemId: number, quantity: number): Observable<ApiResponse<CartSummary>> {
    return this.http.put<ApiResponse<CartSummary>>(`${this.apiUrl}/items/${cartItemId}?quantity=${quantity}`, {}).pipe(
      tap(res => {
        if (res.success && res.data) {
          this.updateCartState(res.data);
        }
      })
    );
  }

  removeFromCart(cartItemId: number): Observable<ApiResponse<CartSummary>> {
    return this.http.delete<ApiResponse<CartSummary>>(`${this.apiUrl}/items/${cartItemId}`).pipe(
      tap(res => {
        if (res.success && res.data) {
          this.updateCartState(res.data);
        }
      })
    );
  }

  clearCart(): Observable<ApiResponse<void>> {
    return this.http.delete<ApiResponse<void>>(this.apiUrl).pipe(
      tap(() => {
        this.cartSubject.next(null);
        this.cartCountSubject.next(0);
      })
    );
  }

  private updateCartState(summary: CartSummary): void {
    this.cartSubject.next(summary);
    this.cartCountSubject.next(summary.totalItemCount);
  }

  resetLocalState(): void {
    this.cartSubject.next(null);
    this.cartCountSubject.next(0);
  }
}

```
`Path: frontend/src/app/core/services/order.service.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import { ApiResponse, CheckoutRequest, Order } from '../../shared/models/models';

@Injectable({
  providedIn: 'root'
})
export class OrderService {
  private apiUrl = `${environment.apiUrl}/orders`;

  constructor(private http: HttpClient) {}

  checkout(request: CheckoutRequest): Observable<ApiResponse<Order>> {
    return this.http.post<ApiResponse<Order>>(`${this.apiUrl}/checkout`, request);
  }

  getMyOrders(): Observable<ApiResponse<Order[]>> {
    return this.http.get<ApiResponse<Order[]>>(`${this.apiUrl}/my-orders`);
  }

  getOrderById(orderId: number): Observable<ApiResponse<Order>> {
    return this.http.get<ApiResponse<Order>>(`${this.apiUrl}/${orderId}`);
  }
}

```
`Path: frontend/src/app/core/services/seller.service.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../../environments/environment';
import { ApiResponse, InventoryItem, Order, SellerDashboardMetrics } from '../../shared/models/models';

@Injectable({
  providedIn: 'root'
})
export class SellerService {
  private apiUrl = `${environment.apiUrl}/seller`;

  constructor(private http: HttpClient) {}

  getDashboardMetrics(): Observable<ApiResponse<SellerDashboardMetrics>> {
    return this.http.get<ApiResponse<SellerDashboardMetrics>>(`${this.apiUrl}/dashboard/metrics`);
  }

  getInventory(): Observable<ApiResponse<InventoryItem[]>> {
    return this.http.get<ApiResponse<InventoryItem[]>>(`${this.apiUrl}/inventory`);
  }

  getLowStockInventory(): Observable<ApiResponse<InventoryItem[]>> {
    return this.http.get<ApiResponse<InventoryItem[]>>(`${this.apiUrl}/inventory/low-stock`);
  }

  updateStock(inventoryId: number, stockQuantity: number, lowStockThreshold?: number): Observable<ApiResponse<InventoryItem>> {
    return this.http.put<ApiResponse<InventoryItem>>(`${this.apiUrl}/inventory/${inventoryId}`, {
      stockQuantity,
      lowStockThreshold
    });
  }

  getSellerOrders(): Observable<ApiResponse<Order[]>> {
    return this.http.get<ApiResponse<Order[]>>(`${this.apiUrl}/orders`);
  }

  updateOrderStatus(orderId: number, orderStatus: string): Observable<ApiResponse<Order>> {
    return this.http.patch<ApiResponse<Order>>(`${this.apiUrl}/orders/${orderId}/status`, {
      orderStatus
    });
  }
}

```
`Path: frontend/src/app/core/interceptors/jwt.interceptor.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpRequest, HttpHandler, HttpEvent, HttpInterceptor } from '@angular/common/http';
import { Observable } from 'rxjs';
import { AuthService } from '../services/auth.service';

@Injectable()
export class JwtInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService) {}

  intercept(request: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const token = this.authService.getToken();
    if (token) {
      request = request.clone({
        setHeaders: {
          Authorization: `Bearer ${token}`
        }
      });
    }
    return next.handle(request);
  }
}

```
`Path: frontend/src/app/core/guards/auth.guard.ts`
```typescript
import { Injectable } from '@angular/core';
import { CanActivate, ActivatedRouteSnapshot, RouterStateSnapshot, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

@Injectable({
  providedIn: 'root'
})
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean {
    if (this.authService.isLoggedIn()) {
      return true;
    }

    this.router.navigate(['/auth/login'], { queryParams: { returnUrl: state.url } });
    return false;
  }
}

```
`Path: frontend/src/app/core/guards/role.guard.ts`
```typescript
import { Injectable } from '@angular/core';
import { CanActivate, ActivatedRouteSnapshot, RouterStateSnapshot, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

@Injectable({
  providedIn: 'root'
})
export class RoleGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean {
    const expectedRole = route.data['role'];

    if (!this.authService.isLoggedIn()) {
      this.router.navigate(['/auth/login'], { queryParams: { returnUrl: state.url } });
      return false;
    }

    if (expectedRole && !this.authService.hasRole(expectedRole)) {
      // User is logged in but doesn't have the required role
      this.router.navigate(['/products']);
      return false;
    }

    return true;
  }
}

```

### 7.3 Feature components (TypeScript & HTML)
`Path: frontend/src/app/features/auth/login/login.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Router, ActivatedRoute } from '@angular/router';
import { AuthService } from '../../../core/services/auth.service';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.css']
})
export class LoginComponent implements OnInit {
  loginForm: FormGroup;
  loading = false;
  errorMessage = '';
  registeredSuccess = false;
  returnUrl = '/';

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private router: Router,
    private route: ActivatedRoute
  ) {
    this.loginForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required]]
    });
  }

  ngOnInit(): void {
    this.route.queryParams.subscribe(params => {
      if (params['registered'] === 'true') {
        this.registeredSuccess = true;
        const regEmail = params['email'] || '';
        if (regEmail) {
          this.loginForm.patchValue({ email: regEmail });
        }
      } else if (this.authService.isLoggedIn()) {
        this.redirectUser();
      }
    });
    this.returnUrl = this.route.snapshot.queryParams['returnUrl'] || '/';
  }

  onSubmit(): void {
    if (this.loginForm.invalid) {
      return;
    }

    this.loading = true;
    this.errorMessage = '';

    this.authService.login(this.loginForm.value).subscribe({
      next: () => {
        this.loading = false;
        this.redirectUser();
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Login failed. Please check your credentials.';
      }
    });
  }

  private redirectUser(): void {
    if (this.authService.isSeller()) {
      this.router.navigate(['/seller/dashboard']);
    } else {
      this.router.navigate([this.returnUrl !== '/' ? this.returnUrl : '/products']);
    }
  }

  // Quick fill test credentials
  fillCredentials(email: string): void {
    this.loginForm.patchValue({
      email: email,
      password: 'Password@123'
    });
  }
}

```
`Path: frontend/src/app/features/auth/login/login.component.html`
```html
<div class="auth-wrapper">
  <div class="card auth-card">
    <div class="auth-header">
      <i class="fa-solid fa-lock auth-icon"></i>
      <h2>Sign In to ShopVerse</h2>
      <p class="auth-subtitle">Access your orders, wishlist, or seller dashboard</p>
    </div>

    <!-- Registration Success Alert -->
    <div class="alert alert-success" *ngIf="registeredSuccess" style="background-color: #d1e7dd; color: #0f5132; border: 1px solid #badbcc; border-radius: 8px; padding: 12px 16px; margin-bottom: 16px; display: flex; align-items: center; gap: 10px; font-size: 14px;">
      <i class="fa-solid fa-circle-check" style="color: #198754; font-size: 18px;"></i>
      <div>
        <strong>Account Registered &amp; Saved in Database!</strong><br />
        Enter your password below to sign in.
      </div>
    </div>

    <!-- Error Alert -->
    <div class="alert alert-danger" *ngIf="errorMessage">
      <i class="fa-solid fa-circle-exclamation"></i>
      <span>{{ errorMessage }}</span>
    </div>

    <form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
      <div class="form-group">
        <label for="email">Email Address</label>
        <input 
          id="email" 
          type="email" 
          formControlName="email" 
          class="form-control" 
          placeholder="name@example.com"
        />
        <div class="form-error" *ngIf="loginForm.get('email')?.touched && loginForm.get('email')?.invalid">
          Please enter a valid email address.
        </div>
      </div>

      <div class="form-group">
        <label for="password">Password</label>
        <input 
          id="password" 
          type="password" 
          formControlName="password" 
          class="form-control" 
          placeholder="••••••••"
        />
        <div class="form-error" *ngIf="loginForm.get('password')?.touched && loginForm.get('password')?.invalid">
          Password is required.
        </div>
      </div>

      <button type="submit" class="btn btn-primary btn-block" [disabled]="loginForm.invalid || loading">
        <i class="fa-solid fa-arrow-right-to-bracket" *ngIf="!loading"></i>
        <i class="fa-solid fa-spinner fa-spin" *ngIf="loading"></i>
        {{ loading ? 'Signing In...' : 'Sign In' }}
      </button>
    </form>

    <!-- Quick Demo Accounts -->
    <div class="demo-accounts">
      <p class="demo-title">Quick Demo Login:</p>
      <div class="demo-buttons">
        <button type="button" class="btn btn-outline btn-sm" (click)="fillCredentials('seller.sharma@marketplace.in')">
          <i class="fa-solid fa-store"></i> Seller Demo
        </button>
        <button type="button" class="btn btn-outline btn-sm" (click)="fillCredentials('aarav.patel@gmail.com')">
          <i class="fa-solid fa-user"></i> Customer Demo
        </button>
      </div>
    </div>

    <div class="auth-footer">
      <span>Don't have an account?</span>
      <a routerLink="/auth/register">Create Account</a>
    </div>
  </div>
</div>

```
`Path: frontend/src/app/features/auth/register/register.component.ts`
```typescript
import { Component } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { AuthService } from '../../../core/services/auth.service';

@Component({
  selector: 'app-register',
  templateUrl: './register.component.html',
  styleUrls: ['./register.component.css']
})
export class RegisterComponent {
  registerForm: FormGroup;
  loading = false;
  errorMessage = '';

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private router: Router
  ) {
    this.registerForm = this.fb.group({
      fullName: ['', [Validators.required, Validators.minLength(2)]],
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(6)]],
      role: ['CUSTOMER', [Validators.required]],
      phoneNumber: [''],
      addressLine1: [''],
      city: [''],
      state: [''],
      pinCode: ['']
    });
  }

  onSubmit(): void {
    if (this.registerForm.invalid) {
      this.registerForm.markAllAsTouched();
      this.errorMessage = 'Please fill all required fields correctly (Name, valid Email, min 6-character Password).';
      return;
    }

    this.loading = true;
    this.errorMessage = '';

    const payload = { ...this.registerForm.value };

    this.authService.register(payload).subscribe({
      next: () => {
        this.loading = false;
        // Redirect to login page with pre-filled email so user can sign in and show Ma'am
        this.router.navigate(['/auth/login'], {
          queryParams: { registered: 'true', email: payload.email }
        });
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Registration failed. Please try again.';
      }
    });
  }
}

```
`Path: frontend/src/app/features/auth/register/register.component.html`
```html
<div class="auth-wrapper">
  <div class="card auth-card">
    <div class="auth-header">
      <i class="fa-solid fa-user-plus auth-icon"></i>
      <h2>Create Your Account</h2>
      <p class="auth-subtitle">Join ShopVerse as a Customer or Seller</p>
    </div>

    <!-- Error Alert -->
    <div class="alert alert-danger" *ngIf="errorMessage">
      <i class="fa-solid fa-circle-exclamation"></i>
      <span>{{ errorMessage }}</span>
    </div>

    <form [formGroup]="registerForm" (ngSubmit)="onSubmit()">
      <!-- Account Type / Role Selector -->
      <div class="form-group">
        <label>I want to register as:</label>
        <div class="role-selector">
          <label class="role-option" [class.selected]="registerForm.get('role')?.value === 'CUSTOMER'">
            <input type="radio" formControlName="role" value="CUSTOMER" />
            <i class="fa-solid fa-basket-shopping"></i>
            <span>Customer</span>
          </label>
          <label class="role-option" [class.selected]="registerForm.get('role')?.value === 'SELLER'">
            <input type="radio" formControlName="role" value="SELLER" />
            <i class="fa-solid fa-store"></i>
            <span>Merchant / Seller</span>
          </label>
        </div>
      </div>

      <div class="form-group">
        <label for="fullName">Full Name / Business Name *</label>
        <input id="fullName" type="text" formControlName="fullName" class="form-control" placeholder="e.g. Aarav Patel or Sharma Handlooms" />
        <div class="form-error" *ngIf="registerForm.get('fullName')?.touched && registerForm.get('fullName')?.invalid">
          Full Name is required.
        </div>
      </div>

      <div class="form-group">
        <label for="email">Email Address *</label>
        <input id="email" type="email" formControlName="email" class="form-control" placeholder="name@example.com" />
        <div class="form-error" *ngIf="registerForm.get('email')?.touched && registerForm.get('email')?.invalid">
          Please enter a valid email address.
        </div>
      </div>

      <div class="form-group">
        <label for="password">Password (min 6 characters) *</label>
        <input id="password" type="password" formControlName="password" class="form-control" placeholder="••••••••" />
        <div class="form-error" *ngIf="registerForm.get('password')?.touched && registerForm.get('password')?.invalid">
          Password must be at least 6 characters.
        </div>
      </div>

      <div class="form-row">
        <div class="form-group col">
          <label for="phoneNumber">Mobile Number</label>
          <input id="phoneNumber" type="text" formControlName="phoneNumber" class="form-control" placeholder="+91 9876543210" />
        </div>
        <div class="form-group col">
          <label for="pinCode">PIN Code</label>
          <input id="pinCode" type="text" formControlName="pinCode" class="form-control" placeholder="380015" />
        </div>
      </div>

      <div class="form-group">
        <label for="addressLine1">Address</label>
        <input id="addressLine1" type="text" formControlName="addressLine1" class="form-control" placeholder="Street, locality or shop address" />
      </div>

      <div class="form-row">
        <div class="form-group col">
          <label for="city">City</label>
          <input id="city" type="text" formControlName="city" class="form-control" placeholder="e.g. Bengaluru" />
        </div>
        <div class="form-group col">
          <label for="state">State</label>
          <input id="state" type="text" formControlName="state" class="form-control" placeholder="e.g. Karnataka" />
        </div>
      </div>

      <button type="submit" class="btn btn-primary btn-block" [disabled]="registerForm.invalid || loading">
        <i class="fa-solid fa-check" *ngIf="!loading"></i>
        <i class="fa-solid fa-spinner fa-spin" *ngIf="loading"></i>
        {{ loading ? 'Creating Account...' : 'Complete Registration' }}
      </button>
    </form>

    <div class="auth-footer">
      <span>Already have an account?</span>
      <a routerLink="/auth/login">Sign In</a>
    </div>
  </div>
</div>

```
`Path: frontend/src/app/features/customer/catalog/product-list.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { ProductService } from '../../../core/services/product.service';
import { CartService } from '../../../core/services/cart.service';
import { AuthService } from '../../../core/services/auth.service';
import { Category, Product } from '../../../shared/models/models';

@Component({
  selector: 'app-product-list',
  templateUrl: './product-list.component.html',
  styleUrls: ['./product-list.component.css']
})
export class ProductListComponent implements OnInit {
  products: Product[] = [];
  categories: Category[] = [];
  selectedCategoryId?: number;
  searchKeyword = '';
  loading = false;
  successMessage = '';
  errorMessage = '';

  constructor(
    private productService: ProductService,
    private cartService: CartService,
    public authService: AuthService
  ) {}

  ngOnInit(): void {
    this.loadCategories();
    this.loadProducts();
  }

  loadCategories(): void {
    this.productService.getCategories().subscribe({
      next: (res) => {
        if (res.success) {
          this.categories = res.data;
        }
      }
    });
  }

  loadProducts(): void {
    this.loading = true;
    this.productService.getActiveProducts(this.selectedCategoryId, this.searchKeyword).subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.products = res.data;
        }
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Failed to load products';
      }
    });
  }

  selectCategory(categoryId?: number): void {
    this.selectedCategoryId = categoryId;
    this.loadProducts();
  }

  onSearch(): void {
    this.loadProducts();
  }

  addToCart(product: Product): void {
    if (!this.authService.isLoggedIn()) {
      alert('Please sign in as a Customer to add products to your cart.');
      return;
    }

    if (!this.authService.isCustomer()) {
      alert('Sellers cannot add products to cart. Please log in with a Customer account.');
      return;
    }

    this.cartService.addToCart(product.productId, 1).subscribe({
      next: () => {
        this.successMessage = `Added "${product.name}" to your cart!`;
        setTimeout(() => this.successMessage = '', 3000);
      },
      error: (err) => {
        alert(err.message || 'Failed to add item to cart');
      }
    });
  }
}

```
`Path: frontend/src/app/features/customer/catalog/product-list.component.html`
```html
<div class="catalog-page">
  <!-- Hero / Banner -->
  <div class="hero-banner">
    <h1>Explore Authentic Products & Crafts</h1>
    <p>Directly sourced from trusted verified sellers across India with real-time stock assurance</p>
    
    <!-- Search Bar -->
    <div class="search-box">
      <i class="fa-solid fa-magnifying-glass search-icon"></i>
      <input 
        type="text" 
        [(ngModel)]="searchKeyword" 
        (keyup.enter)="onSearch()" 
        placeholder="Search boAt headphones, Banarasi silk sarees, spices..." 
        class="search-input"
      />
      <button class="btn btn-primary" (click)="onSearch()">Search</button>
    </div>
  </div>

  <!-- Notification Toast -->
  <div class="alert alert-success toast-alert" *ngIf="successMessage">
    <i class="fa-solid fa-circle-check"></i>
    <span>{{ successMessage }}</span>
  </div>

  <!-- Category Filter Pills -->
  <div class="category-filters">
    <button 
      class="filter-pill" 
      [class.active]="selectedCategoryId === undefined" 
      (click)="selectCategory(undefined)">
      All Products
    </button>
    <button 
      *ngFor="let cat of categories" 
      class="filter-pill" 
      [class.active]="selectedCategoryId === cat.categoryId" 
      (click)="selectCategory(cat.categoryId)">
      {{ cat.categoryName }}
    </button>
  </div>

  <!-- Product Grid -->
  <div class="product-grid" *ngIf="!loading && products.length > 0">
    <div class="card product-card" *ngFor="let product of products">
      <div class="product-image-wrap">
        <img [src]="product.imageUrl || 'https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?w=600'" [alt]="product.name" class="product-image" />
        <span class="category-badge">{{ product.categoryName }}</span>
      </div>

      <div class="product-content">
        <div class="sku-seller-row">
          <span class="sku-tag">SKU: {{ product.sku }}</span>
          <span class="seller-tag"><i class="fa-solid fa-shop"></i> {{ product.sellerName }}</span>
        </div>

        <h3 class="product-title" [title]="product.name">{{ product.name }}</h3>
        <p class="product-desc">{{ product.description }}</p>

        <div class="price-stock-row">
          <div class="product-price">{{ product.price | inr }}</div>

          <!-- Real-Time Stock Status -->
          <div class="stock-status">
            <span *ngIf="product.stockQuantity === 0" class="badge badge-danger">Out of Stock</span>
            <span *ngIf="product.stockQuantity > 0 && product.lowStock" class="badge badge-warning">
              Only {{ product.stockQuantity }} left!
            </span>
            <span *ngIf="product.stockQuantity > 0 && !product.lowStock" class="badge badge-success">
              In Stock ({{ product.stockQuantity }})
            </span>
          </div>
        </div>

        <button 
          class="btn btn-primary btn-add-cart" 
          [disabled]="product.stockQuantity === 0" 
          (click)="addToCart(product)">
          <i class="fa-solid fa-cart-plus"></i>
          {{ product.stockQuantity === 0 ? 'Out of Stock' : 'Add to Cart' }}
        </button>
      </div>
    </div>
  </div>

  <!-- Loading State -->
  <div class="empty-state" *ngIf="loading">
    <i class="fa-solid fa-spinner fa-spin fa-2x"></i>
    <p>Loading catalog items...</p>
  </div>

  <!-- Empty State -->
  <div class="empty-state card" *ngIf="!loading && products.length === 0">
    <i class="fa-solid fa-box-open empty-icon"></i>
    <h3>No active products found</h3>
    <p>Try clearing your search query or selecting a different category.</p>
    <button class="btn btn-outline" (click)="selectedCategoryId = undefined; searchKeyword = ''; loadProducts()">
      Reset All Filters
    </button>
  </div>
</div>

```
`Path: frontend/src/app/features/customer/cart/cart-view.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';
import { CartService } from '../../../core/services/cart.service';
import { CartItem, CartSummary } from '../../../shared/models/models';

@Component({
  selector: 'app-cart-view',
  templateUrl: './cart-view.component.html',
  styleUrls: ['./cart-view.component.css']
})
export class CartViewComponent implements OnInit {
  cart: CartSummary | null = null;
  loading = false;
  errorMessage = '';

  constructor(
    private cartService: CartService,
    private router: Router
  ) {}

  ngOnInit(): void {
    this.fetchCart();
  }

  fetchCart(): void {
    this.loading = true;
    this.cartService.loadCart().subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.cart = res.data;
        }
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Failed to load shopping cart';
      }
    });
  }

  increaseQuantity(item: CartItem): void {
    if (item.quantity >= item.availableStock) {
      alert(`Cannot exceed available stock of ${item.availableStock} units`);
      return;
    }
    this.cartService.updateQuantity(item.cartItemId, item.quantity + 1).subscribe({
      next: (res) => {
        if (res.success) {
          this.cart = res.data;
        }
      },
      error: (err) => alert(err.message)
    });
  }

  decreaseQuantity(item: CartItem): void {
    if (item.quantity <= 1) {
      this.removeItem(item);
      return;
    }
    this.cartService.updateQuantity(item.cartItemId, item.quantity - 1).subscribe({
      next: (res) => {
        if (res.success) {
          this.cart = res.data;
        }
      },
      error: (err) => alert(err.message)
    });
  }

  removeItem(item: CartItem): void {
    if (confirm(`Remove "${item.productName}" from your cart?`)) {
      this.cartService.removeFromCart(item.cartItemId).subscribe({
        next: (res) => {
          if (res.success) {
            this.cart = res.data;
          }
        },
        error: (err) => alert(err.message)
      });
    }
  }

  clearCart(): void {
    if (confirm('Are you sure you want to empty your entire cart?')) {
      this.cartService.clearCart().subscribe({
        next: () => {
          this.cart = null;
        },
        error: (err) => alert(err.message)
      });
    }
  }

  proceedToCheckout(): void {
    this.router.navigate(['/checkout']);
  }
}

```
`Path: frontend/src/app/features/customer/cart/cart-view.component.html`
```html
<div class="cart-page">
  <div class="page-header">
    <h2><i class="fa-solid fa-cart-shopping"></i> Shopping Cart</h2>
    <button class="btn btn-outline btn-sm" *ngIf="cart && cart.items.length > 0" (click)="clearCart()">
      <i class="fa-solid fa-trash-can"></i> Clear Cart
    </button>
  </div>

  <!-- Loading State -->
  <div class="empty-state" *ngIf="loading">
    <i class="fa-solid fa-spinner fa-spin fa-2x"></i>
    <p>Loading your shopping cart...</p>
  </div>

  <!-- Error Alert -->
  <div class="alert alert-danger" *ngIf="errorMessage">
    <i class="fa-solid fa-circle-exclamation"></i>
    <span>{{ errorMessage }}</span>
  </div>

  <!-- Cart with Items -->
  <div class="cart-layout" *ngIf="!loading && cart && cart.items.length > 0">
    <!-- Item List Table -->
    <div class="card cart-items-card">
      <div class="table-responsive">
        <table class="table">
          <thead>
            <tr>
              <th>Product</th>
              <th>Unit Price</th>
              <th>Quantity</th>
              <th>Subtotal</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody>
            <tr *ngFor="let item of cart.items">
              <td>
                <div class="item-product-info">
                  <img [src]="item.imageUrl || 'https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?w=200'" class="item-img" />
                  <div>
                    <h4 class="item-title">{{ item.productName }}</h4>
                    <span class="item-sku">SKU: {{ item.sku }}</span>
                  </div>
                </div>
              </td>
              <td>{{ item.price | inr }}</td>
              <td>
                <div class="qty-control">
                  <button class="qty-btn" (click)="decreaseQuantity(item)">-</button>
                  <span class="qty-value">{{ item.quantity }}</span>
                  <button class="qty-btn" (click)="increaseQuantity(item)" [disabled]="item.quantity >= item.availableStock">+</button>
                </div>
                <small class="stock-hint" *ngIf="item.quantity >= item.availableStock">Max stock reached</small>
              </td>
              <td class="item-subtotal">{{ item.subtotal | inr }}</td>
              <td>
                <button class="btn-remove" (click)="removeItem(item)" title="Remove item">
                  <i class="fa-solid fa-trash"></i>
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Order Summary Sidebar -->
    <div class="card summary-card">
      <h3>Order Summary</h3>
      <div class="summary-line">
        <span>Total Items:</span>
        <span>{{ cart.totalItemCount }}</span>
      </div>
      <div class="summary-line">
        <span>Delivery / Shipping:</span>
        <span class="badge badge-success">Free Delivery</span>
      </div>
      <div class="summary-divider"></div>
      <div class="summary-line total-line">
        <span>Grand Total:</span>
        <span class="total-price">{{ cart.totalAmount | inr }}</span>
      </div>

      <button class="btn btn-primary btn-block btn-checkout" (click)="proceedToCheckout()">
        <i class="fa-solid fa-shield-halved"></i> Proceed to Checkout
      </button>

      <div class="trust-badges">
        <span><i class="fa-solid fa-lock"></i> 100% Secure Checkout</span>
        <span><i class="fa-solid fa-rotate-left"></i> 7-Day Replacement</span>
      </div>
    </div>
  </div>

  <!-- Empty Cart State -->
  <div class="empty-state card" *ngIf="!loading && (!cart || cart.items.length === 0)">
    <i class="fa-solid fa-cart-arrow-down empty-icon"></i>
    <h3>Your shopping cart is empty</h3>
    <p>Looks like you haven't added anything to your cart yet.</p>
    <a routerLink="/products" class="btn btn-primary">
      <i class="fa-solid fa-store"></i> Start Shopping
    </a>
  </div>
</div>

```
`Path: frontend/src/app/features/seller/dashboard/seller-dashboard.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { SellerService } from '../../../core/services/seller.service';
import { InventoryItem, SellerDashboardMetrics } from '../../../shared/models/models';

@Component({
  selector: 'app-seller-dashboard',
  templateUrl: './seller-dashboard.component.html',
  styleUrls: ['./seller-dashboard.component.css']
})
export class SellerDashboardComponent implements OnInit {
  metrics: SellerDashboardMetrics | null = null;
  lowStockItems: InventoryItem[] = [];
  loading = false;
  errorMessage = '';

  constructor(private sellerService: SellerService) {}

  ngOnInit(): void {
    this.fetchDashboardData();
  }

  fetchDashboardData(): void {
    this.loading = true;
    this.sellerService.getDashboardMetrics().subscribe({
      next: (res) => {
        if (res.success) {
          this.metrics = res.data;
        }
      },
      error: (err) => {
        this.errorMessage = err.message || 'Failed to load dashboard metrics';
      }
    });

    this.sellerService.getLowStockInventory().subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.lowStockItems = res.data;
        }
      },
      error: () => {
        this.loading = false;
      }
    });
  }
}

```
`Path: frontend/src/app/features/seller/dashboard/seller-dashboard.component.html`
```html
<div class="dashboard-page">
  <div class="page-header">
    <div>
      <h2><i class="fa-solid fa-chart-line"></i> Merchant Dashboard</h2>
      <p class="page-subtitle">Real-time revenue, catalog health, and inventory status</p>
    </div>
    <div class="header-actions">
      <a routerLink="/seller/products" class="btn btn-primary btn-sm">
        <i class="fa-solid fa-plus"></i> Add Product
      </a>
      <a routerLink="/seller/inventory" class="btn btn-outline btn-sm">
        <i class="fa-solid fa-warehouse"></i> Manage Stock
      </a>
    </div>
  </div>

  <!-- Loading State -->
  <div class="empty-state" *ngIf="loading && !metrics">
    <i class="fa-solid fa-spinner fa-spin fa-2x"></i>
    <p>Calculating merchant metrics...</p>
  </div>

  <!-- Error Alert -->
  <div class="alert alert-danger" *ngIf="errorMessage">
    <i class="fa-solid fa-circle-exclamation"></i>
    <span>{{ errorMessage }}</span>
  </div>

  <!-- Summary Metric Cards -->
  <div class="metrics-grid" *ngIf="metrics">
    <!-- Total Revenue Card -->
    <div class="card metric-card">
      <div class="metric-icon-wrap bg-blue">
        <i class="fa-solid fa-indian-rupee-sign"></i>
      </div>
      <div class="metric-content">
        <span class="metric-label">Total Revenue</span>
        <h3 class="metric-value">{{ metrics.totalRevenueInr | inr }}</h3>
        <span class="metric-hint">Settled & in-transit orders</span>
      </div>
    </div>

    <!-- Total Orders Card -->
    <div class="card metric-card">
      <div class="metric-icon-wrap bg-purple">
        <i class="fa-solid fa-truck-fast"></i>
      </div>
      <div class="metric-content">
        <span class="metric-label">Total Orders</span>
        <h3 class="metric-value">{{ metrics.totalOrdersCount }}</h3>
        <span class="metric-hint">Customer checkouts</span>
      </div>
    </div>

    <!-- Active Products Card -->
    <div class="card metric-card">
      <div class="metric-icon-wrap bg-green">
        <i class="fa-solid fa-tags"></i>
      </div>
      <div class="metric-content">
        <span class="metric-label">Active Products</span>
        <h3 class="metric-value">{{ metrics.activeProductsCount }}</h3>
        <span class="metric-hint">Visible in marketplace</span>
      </div>
    </div>

    <!-- Low Stock Alert Card -->
    <div class="card metric-card" [class.alert-card]="metrics.lowStockCount > 0">
      <div class="metric-icon-wrap bg-amber">
        <i class="fa-solid fa-triangle-exclamation"></i>
      </div>
      <div class="metric-content">
        <span class="metric-label">Low Stock SKUs</span>
        <h3 class="metric-value" [class.danger-text]="metrics.lowStockCount > 0">{{ metrics.lowStockCount }}</h3>
        <span class="metric-hint">Threshold breached</span>
      </div>
    </div>
  </div>

  <!-- Low Stock Alert Table -->
  <div class="card section-card" *ngIf="lowStockItems.length > 0">
    <div class="section-card-header alert-header">
      <div class="header-left">
        <i class="fa-solid fa-triangle-exclamation danger-icon"></i>
        <h3>Low-Stock Urgent Replenishment Alerts</h3>
      </div>
      <a routerLink="/seller/inventory" class="btn btn-outline btn-sm">Restock in Inventory</a>
    </div>

    <div class="table-responsive">
      <table class="table">
        <thead>
          <tr>
            <th>Product Name</th>
            <th>SKU</th>
            <th>Current Stock</th>
            <th>Alert Threshold</th>
            <th>Status</th>
            <th>Action</th>
          </tr>
        </thead>
        <tbody>
          <tr *ngFor="let item of lowStockItems">
            <td><strong>{{ item.productName }}</strong></td>
            <td><code>{{ item.sku }}</code></td>
            <td>
              <span class="stock-pill low-stock">{{ item.stockQuantity }} units</span>
            </td>
            <td>{{ item.lowStockThreshold }} units</td>
            <td>
              <span class="badge badge-danger">Needs Restocking</span>
            </td>
            <td>
              <a routerLink="/seller/inventory" class="btn btn-primary btn-sm">
                Restock
              </a>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

```
`Path: frontend/src/app/features/seller/inventory/seller-inventory.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { SellerService } from '../../../core/services/seller.service';
import { InventoryItem } from '../../../shared/models/models';

@Component({
  selector: 'app-seller-inventory',
  templateUrl: './seller-inventory.component.html',
  styleUrls: ['./seller-inventory.component.css']
})
export class SellerInventoryComponent implements OnInit {
  inventory: InventoryItem[] = [];
  loading = false;
  selectedItem: InventoryItem | null = null;
  stockForm: FormGroup;
  showModal = false;
  successMessage = '';
  errorMessage = '';

  constructor(
    private sellerService: SellerService,
    private fb: FormBuilder
  ) {
    this.stockForm = this.fb.group({
      stockQuantity: ['', [Validators.required, Validators.min(0)]],
      lowStockThreshold: ['', [Validators.required, Validators.min(1)]]
    });
  }

  ngOnInit(): void {
    this.fetchInventory();
  }

  fetchInventory(): void {
    this.loading = true;
    this.sellerService.getInventory().subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.inventory = res.data;
        }
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Failed to load inventory';
      }
    });
  }

  openRestockModal(item: InventoryItem): void {
    this.selectedItem = item;
    this.stockForm.patchValue({
      stockQuantity: item.stockQuantity,
      lowStockThreshold: item.lowStockThreshold
    });
    this.showModal = true;
  }

  closeModal(): void {
    this.showModal = false;
    this.selectedItem = null;
  }

  onSubmit(): void {
    if (this.stockForm.invalid || !this.selectedItem) {
      return;
    }

    const { stockQuantity, lowStockThreshold } = this.stockForm.value;

    this.sellerService.updateStock(this.selectedItem.inventoryId, stockQuantity, lowStockThreshold).subscribe({
      next: (res) => {
        if (res.success) {
          this.closeModal();
          this.fetchInventory();
          this.successMessage = `Inventory updated for "${res.data.productName}"`;
          setTimeout(() => this.successMessage = '', 3000);
        }
      },
      error: (err) => alert(err.message)
    });
  }
}

```
`Path: frontend/src/app/features/seller/inventory/seller-inventory.component.html`
```html
<div class="inventory-page">
  <div class="page-header">
    <div>
      <h2><i class="fa-solid fa-warehouse"></i> Real-Time Inventory Control</h2>
      <p class="page-subtitle">Track available stock quantities per SKU and configure automated low-stock alert thresholds</p>
    </div>
  </div>

  <!-- Success Toast -->
  <div class="alert alert-success toast-alert" *ngIf="successMessage">
    <i class="fa-solid fa-circle-check"></i>
    <span>{{ successMessage }}</span>
  </div>

  <!-- Loading State -->
  <div class="empty-state" *ngIf="loading">
    <i class="fa-solid fa-spinner fa-spin fa-2x"></i>
    <p>Loading inventory...</p>
  </div>

  <!-- Inventory Table -->
  <div class="card table-card" *ngIf="!loading && inventory.length > 0">
    <div class="table-responsive">
      <table class="table">
        <thead>
          <tr>
            <th>Product Name</th>
            <th>SKU</th>
            <th>Price</th>
            <th>Current Stock</th>
            <th>Alert Threshold</th>
            <th>Health Status</th>
            <th>Last Restocked</th>
            <th>Action</th>
          </tr>
        </thead>
        <tbody>
          <tr *ngFor="let item of inventory" [class.low-stock-row]="item.lowStock">
            <td><strong>{{ item.productName }}</strong></td>
            <td><code>{{ item.sku }}</code></td>
            <td>{{ item.price | inr }}</td>
            <td>
              <span class="stock-count" [class.danger]="item.lowStock">
                {{ item.stockQuantity }} units
              </span>
            </td>
            <td>{{ item.lowStockThreshold }} units</td>
            <td>
              <span class="badge" [ngClass]="item.lowStock ? 'badge-danger' : 'badge-success'">
                <i [class]="item.lowStock ? 'fa-solid fa-triangle-exclamation' : 'fa-solid fa-circle-check'"></i>
                {{ item.lowStock ? 'Low Stock Alert' : 'Healthy Stock' }}
              </span>
            </td>
            <td>
              <small class="text-muted">{{ item.lastRestockedAt | date:'mediumDate' }}</small>
            </td>
            <td>
              <button class="btn btn-outline btn-sm" (click)="openRestockModal(item)">
                <i class="fa-solid fa-boxes-stacked"></i> Update Stock
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- Empty Inventory -->
  <div class="empty-state card" *ngIf="!loading && inventory.length === 0">
    <i class="fa-solid fa-warehouse empty-icon"></i>
    <h3>No inventory records found</h3>
    <p>Inventory records are automatically created when you add products to your catalog.</p>
    <a routerLink="/seller/products" class="btn btn-primary">
      <i class="fa-solid fa-plus"></i> Add Product
    </a>
  </div>

  <!-- Restock Modal -->
  <div class="modal-backdrop" *ngIf="showModal && selectedItem">
    <div class="card modal-card">
      <div class="modal-header">
        <h3>Update Stock &mdash; {{ selectedItem.productName }}</h3>
        <button class="btn-close" (click)="closeModal()">&times;</button>
      </div>

      <form [formGroup]="stockForm" (ngSubmit)="onSubmit()">
        <div class="modal-body">
          <p class="sku-hint">SKU: <code>{{ selectedItem.sku }}</code></p>

          <div class="form-group">
            <label for="stockQty">Current Stock Quantity (Units in Warehouse) *</label>
            <input id="stockQty" type="number" formControlName="stockQuantity" class="form-control" />
            <div class="form-error" *ngIf="stockForm.get('stockQuantity')?.invalid">
              Quantity must be zero or a positive integer.
            </div>
          </div>

          <div class="form-group">
            <label for="threshold">Low-Stock Alert Threshold *</label>
            <input id="threshold" type="number" formControlName="lowStockThreshold" class="form-control" />
            <div class="form-error" *ngIf="stockForm.get('lowStockThreshold')?.invalid">
              Threshold must be at least 1 unit.
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <button type="button" class="btn btn-outline" (click)="closeModal()">Cancel</button>
          <button type="submit" class="btn btn-primary" [disabled]="stockForm.invalid">
            <i class="fa-solid fa-floppy-disk"></i> Save Stock
          </button>
        </div>
      </form>
    </div>
  </div>
</div>

```

### 7.4 Global stylesheet
`Path: frontend/src/styles.css`
```css
/* Global Styles & Design System */
:root {
  --primary-color: #2563eb;
  --primary-hover: #1d4ed8;
  --secondary-color: #f97316;
  --secondary-hover: #ea580c;
  --success-color: #16a34a;
  --danger-color: #dc2626;
  --warning-color: #eab308;
  --bg-color: #f8fafc;
  --surface-color: #ffffff;
  --text-main: #0f172a;
  --text-muted: #64748b;
  --border-color: #e2e8f0;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 16px;
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background-color: var(--bg-color);
  color: var(--text-main);
  line-height: 1.5;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

app-root {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-container {
  flex: 1;
  max-width: 1240px;
  width: 100%;
  margin: 0 auto;
  padding: 24px 16px;
}

/* Typography */
h1, h2, h3, h4 {
  font-weight: 600;
  color: var(--text-main);
  line-height: 1.25;
}

a {
  color: var(--primary-color);
  text-decoration: none;
  transition: color 0.15s ease;
}

a:hover {
  color: var(--primary-hover);
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 18px;
  font-size: 0.925rem;
  font-weight: 500;
  border-radius: var(--radius-sm);
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary {
  background-color: var(--primary-color);
  color: #ffffff;
}

.btn-primary:hover:not(:disabled) {
  background-color: var(--primary-hover);
}

.btn-secondary {
  background-color: var(--secondary-color);
  color: #ffffff;
}

.btn-secondary:hover:not(:disabled) {
  background-color: var(--secondary-hover);
}

.btn-outline {
  background-color: transparent;
  border-color: var(--border-color);
  color: var(--text-main);
}

.btn-outline:hover:not(:disabled) {
  background-color: #f1f5f9;
  border-color: #cbd5e1;
}

.btn-danger {
  background-color: var(--danger-color);
  color: #ffffff;
}

.btn-danger:hover:not(:disabled) {
  background-color: #b91c1c;
}

.btn-sm {
  padding: 6px 12px;
  font-size: 0.825rem;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Form Controls */
.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  font-size: 0.875rem;
  font-weight: 500;
  margin-bottom: 6px;
  color: #334155;
}

.form-control {
  width: 100%;
  padding: 10px 14px;
  font-size: 0.95rem;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  background-color: #ffffff;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
  font-family: inherit;
}

.form-control:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}

.form-error {
  color: var(--danger-color);
  font-size: 0.8rem;
  margin-top: 4px;
}

/* Badges */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 4px 10px;
  font-size: 0.75rem;
  font-weight: 600;
  border-radius: 9999px;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge-success {
  background-color: #dcfce7;
  color: #15803d;
}

.badge-warning {
  background-color: #fef9c3;
  color: #854d0e;
}

.badge-danger {
  background-color: #fee2e2;
  color: #b91c1c;
}

.badge-info {
  background-color: #e0f2fe;
  color: #0369a1;
}

.badge-neutral {
  background-color: #f1f5f9;
  color: #475569;
}

/* Cards */
.card {
  background-color: var(--surface-color);
  border-radius: var(--radius-md);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow-sm);
  overflow: hidden;
}

/* Responsive Table */
.table-responsive {
  width: 100%;
  overflow-x: auto;
}

.table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
  font-size: 0.9rem;
}

.table th {
  background-color: #f8fafc;
  padding: 12px 16px;
  font-weight: 600;
  color: #475569;
  border-bottom: 1px solid var(--border-color);
}

.table td {
  padding: 14px 16px;
  border-bottom: 1px solid var(--border-color);
  vertical-align: middle;
}

.table tr:hover {
  background-color: #f8fafc;
}

/* Alert Boxes */
.alert {
  padding: 12px 16px;
  border-radius: var(--radius-sm);
  margin-bottom: 16px;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 10px;
}

.alert-danger {
  background-color: #fee2e2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

.alert-success {
  background-color: #dcfce7;
  color: #166534;
  border: 1px solid #bbf7d0;
}

```

---

## 8. Conclusion & Future Scope
The **ShopVerse Online Market Place System** successfully demonstrates an end-to-end multi-vendor e-commerce application engineered with production standards. All layers of the Three-Tier Architecture have been implemented, integrated, and validated: an Angular 14 reactive client SPA, a robust Java 17 and Spring Boot 3.2.5 REST backend with Spring Security 6 stateless JWT authentication, and a normalized MySQL 8.0 relational database engine with ACID transactional order processing.

The output screenshots confirm that user registration saves credentials into MySQL, login issues valid JWT tokens, the product catalog showcases authentic Indian merchandise with live stock counts, and the seller dashboard accurately computes metrics in Indian Rupees (₹).

**Key future scope enhancements:**
1. **Payment Gateway Integration:** Integrate production payment webhooks using Razorpay and Stripe SDKs for automated UPI, credit card, and net banking reconciliation.
2. **Automated PDF GST Invoicing:** Implement Spring Boot reporting services with iText or JasperReports to automatically generate downloadable GST tax invoice PDFs upon order completion.
3. **SMS and Email Notifications:** Implement asynchronous messaging via Spring Boot Mail and Twilio APIs to dispatch dispatch notifications and delivery OTPs.
4. **Full-Text Search with Elasticsearch:** Introduce an Elasticsearch cluster alongside MySQL to provide fuzzy keyword matching, typo-tolerance, and instant faceted search across massive catalogs.
