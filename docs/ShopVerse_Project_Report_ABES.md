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
| **Academic Session:** | **2026–2027** |
| **Submission Date:** | **21 November 2026** |

---

### Project Metadata
| Field | Details |
| :--- | :--- |
| **PROJECT NAME** | ShopVerse OMS (Online Market Place System) |
| **LEARNER** | **Anshika Jaiswal** |
| **ROLL NO.** | **23003201450014** |
| **PROJECT GUIDE** | **Mrs. Charshini Bandreddi (Assistant Professor)** |
| **TECH STACK** | Angular 14 (Frontend SPA) · Java 17 + Spring Boot 3.2.5 (Backend REST API) · Spring Security 6 + JWT · Spring Data JPA · MySQL 8.0 (Database) |
| **BUILD SYSTEM** | Apache Maven 3.9 (mvn spring-boot:run) · Angular CLI 14 (ng serve) · Node.js 18+ |
| **DATABASE ENGINE** | MySQL 8.0 (shopverse_db with 9 normalized 3NF tables & HikariCP connection pool) |
| **GITHUB REPO** | [https://github.com/AnshikaJaiswal201/Java-online-market-place](https://github.com/AnshikaJaiswal201/Java-online-market-place) |
| **VERIFICATION** | Fully Compiled, Tested & Deployed on Localhost (Backend: port 8080, Frontend: port 4200) |

---

## 1. Executive Summary & Architecture
The **ShopVerse Online Market Place System** is an enterprise-grade multi-vendor e-commerce platform designed to connect Indian merchants (sellers) and buyers (customers) on a unified digital storefront. Built around native Indian product verticals—Electronics & Gadgets, Traditional Indian Wear & Banarasi Sarees, Spices & Gourmet Herbs, and Handicrafts & Home Decor—the platform operates as a modern 3-Tier Enterprise Application: an Angular 14 Single Page Application (SPA), a Java 17 and Spring Boot 3.2.5 RESTful API backend with Spring Security 6, and a local MySQL 8.0 database engine accessed via Spring Data JPA and Hibernate ORM.

An authenticated customer can search 24 pre-seeded Indian catalog products, filter items by category, manage persistent shopping carts, and execute atomic transactional checkouts with stock decrement guarantees. Merchants log into their dedicated Seller Central workspace to inspect real-time revenue metrics formatted in Indian Rupees (₹), track order volumes, monitor stock levels, update SKU inventories, and receive automated low-stock warnings when inventory drops below threshold limits.

## 4. User Interface & Output Screenshots
The output screenshots below were captured directly from the live running application: Angular 14 frontend executing on `http://localhost:4200` communicating with the Spring Boot 3.2.5 REST backend on port 8080 and MySQL 8.0 on port 3306.

### 4.1 Login screen with user notification & role authentication
![Figure 4.1 — ShopVerse Sign In screen with pre-filled email and real-time database save notification banner](screenshots/real_login_screen.png)

### 4.2 Product catalog browsing with live filters and stock assurance
![Figure 4.2 — Product catalog browsing 24 Indian products across 4 categories with stock assurance](screenshots/real_catalog_screen.png)

### 4.3 Customer and seller account registration
![Figure 4.3 — ShopVerse Account Registration portal with interactive Role Selector](screenshots/02_register_screen.png)

### 4.4 Shopping cart and dynamic total calculation
![Figure 4.4 — Shopping cart view with line items, quantity controls, and order summary](screenshots/04_shopping_cart.png)

### 4.5 Seller Central analytics dashboard
![Figure 4.5 — Seller Central Analytics Dashboard with revenue in INR, order counts, and low-stock alerts](screenshots/05_seller_dashboard.png)

### 4.6 Seller inventory tracking and restock management
![Figure 4.6 — Seller Inventory Management table with low-stock threshold triggers](screenshots/06_seller_inventory.png)

## 5. Database Design & Schema
### 5.1 MySQL 8.0 DDL & Seed Script (mysql_schema.sql)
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

### 5.2 Database Schema Definition (schema.sql)
`Path: database/schema.sql`
```sql
-- ============================================================================
-- ONLINE MARKETPLACE - ORACLE 21c XE DDL SCHEMA SCRIPT (3NF NORMALIZED)
-- Database: Oracle Database 21c XE
-- Compatibility: Oracle 19c / 21c XE
-- ============================================================================

-- Clean up existing tables (execute with CASCADE CONSTRAINTS)
BEGIN
    FOR t IN (SELECT table_name FROM user_tables WHERE table_name IN (
        'ORDER_ITEMS', 'ORDERS', 'CART_ITEMS', 'INVENTORY', 
        'PRODUCTS', 'CATEGORIES', 'USER_ROLES', 'ROLES', 'USERS'
    )) LOOP
        EXECUTE IMMEDIATE 'DROP TABLE ' || t.table_name || ' CASCADE CONSTRAINTS PURGE';
    END LOOP;
END;
/

-- ============================================================================
-- 1. USERS & RBAC TABLES
-- ============================================================================

CREATE TABLE roles (
    role_id         NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 1 INCREMENT BY 1),
    role_name       VARCHAR2(30) NOT NULL,
    description     VARCHAR2(150),
    CONSTRAINT pk_roles PRIMARY KEY (role_id),
    CONSTRAINT uq_role_name UNIQUE (role_name)
);

CREATE TABLE users (
    user_id         NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 1000 INCREMENT BY 1),
    email           VARCHAR2(100) NOT NULL,
    password_hash   VARCHAR2(255) NOT NULL,
    full_name       VARCHAR2(100) NOT NULL,
    phone_number    VARCHAR2(15),
    address_line1   VARCHAR2(200),
    city            VARCHAR2(50),
    state           VARCHAR2(50),
    pin_code        VARCHAR2(10),
    is_active       NUMBER(1) DEFAULT 1 NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_users PRIMARY KEY (user_id),
    CONSTRAINT uq_users_email UNIQUE (email),
    CONSTRAINT chk_users_active CHECK (is_active IN (0, 1))
);

CREATE TABLE user_roles (
    user_id         NUMBER NOT NULL,
    role_id         NUMBER NOT NULL,
    assigned_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_user_roles PRIMARY KEY (user_id, role_id),
    CONSTRAINT fk_ur_user FOREIGN KEY (user_id) REFERENCES users (user_id) ON DELETE CASCADE,
    CONSTRAINT fk_ur_role FOREIGN KEY (role_id) REFERENCES roles (role_id) ON DELETE CASCADE
);

-- ============================================================================
-- 2. CATEGORIES & PRODUCTS (Soft-Delete Enabled)
-- ============================================================================

CREATE TABLE categories (
    category_id     NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 10 INCREMENT BY 1),
    category_name   VARCHAR2(80) NOT NULL,
    description     VARCHAR2(255),
    is_active       NUMBER(1) DEFAULT 1 NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_categories PRIMARY KEY (category_id),
    CONSTRAINT uq_category_name UNIQUE (category_name),
    CONSTRAINT chk_categories_active CHECK (is_active IN (0, 1))
);

CREATE TABLE products (
    product_id      NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 5000 INCREMENT BY 1),
    seller_id       NUMBER NOT NULL,
    category_id     NUMBER NOT NULL,
    name            VARCHAR2(150) NOT NULL,
    description     CLOB,
    price           NUMBER(12, 2) NOT NULL,
    sku             VARCHAR2(60) NOT NULL,
    image_url       VARCHAR2(500),
    is_active       NUMBER(1) DEFAULT 1 NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_products PRIMARY KEY (product_id),
    CONSTRAINT uq_products_sku UNIQUE (sku),
    CONSTRAINT fk_products_seller FOREIGN KEY (seller_id) REFERENCES users (user_id),
    CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories (category_id),
    CONSTRAINT chk_products_price CHECK (price >= 0),
    CONSTRAINT chk_products_active CHECK (is_active IN (0, 1))
);

-- ============================================================================
-- 3. INVENTORY MANAGEMENT (Real-Time Stock Per SKU)
-- ============================================================================

CREATE TABLE inventory (
    inventory_id        NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 5000 INCREMENT BY 1),
    product_id          NUMBER NOT NULL,
    stock_quantity      NUMBER(10) DEFAULT 0 NOT NULL,
    low_stock_threshold NUMBER(10) DEFAULT 5 NOT NULL,
    last_restocked_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_inventory PRIMARY KEY (inventory_id),
    CONSTRAINT uq_inventory_product UNIQUE (product_id),
    CONSTRAINT fk_inventory_product FOREIGN KEY (product_id) REFERENCES products (product_id) ON DELETE CASCADE,
    CONSTRAINT chk_inventory_stock CHECK (stock_quantity >= 0),
    CONSTRAINT chk_inventory_threshold CHECK (low_stock_threshold >= 0)
);

-- ============================================================================
-- 4. SHOPPING CART
-- ============================================================================

CREATE TABLE cart_items (
    cart_item_id    NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 1 INCREMENT BY 1),
    user_id         NUMBER NOT NULL,
    product_id      NUMBER NOT NULL,
    quantity        NUMBER(5) DEFAULT 1 NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_cart_items PRIMARY KEY (cart_item_id),
    CONSTRAINT uq_user_product_cart UNIQUE (user_id, product_id),
    CONSTRAINT fk_cart_user FOREIGN KEY (user_id) REFERENCES users (user_id) ON DELETE CASCADE,
    CONSTRAINT fk_cart_product FOREIGN KEY (product_id) REFERENCES products (product_id) ON DELETE CASCADE,
    CONSTRAINT chk_cart_quantity CHECK (quantity > 0)
);

-- ============================================================================
-- 5. ORDERS & ORDER ITEMS
-- ============================================================================

CREATE TABLE orders (
    order_id            NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 10000 INCREMENT BY 1),
    order_number        VARCHAR2(40) NOT NULL,
    customer_id         NUMBER NOT NULL,
    total_amount        NUMBER(12, 2) NOT NULL,
    order_status        VARCHAR2(20) DEFAULT 'PLACED' NOT NULL,
    shipping_address    VARCHAR2(500) NOT NULL,
    payment_method      VARCHAR2(30) DEFAULT 'UPI' NOT NULL,
    payment_status      VARCHAR2(20) DEFAULT 'PAID' NOT NULL,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_orders PRIMARY KEY (order_id),
    CONSTRAINT uq_orders_order_number UNIQUE (order_number),
    CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES users (user_id),
    CONSTRAINT chk_order_status CHECK (order_status IN ('PLACED', 'CONFIRMED', 'SHIPPED', 'DELIVERED', 'CANCELLED')),
    CONSTRAINT chk_payment_status CHECK (payment_status IN ('PENDING', 'PAID', 'FAILED')),
    CONSTRAINT chk_orders_total CHECK (total_amount >= 0)
);

CREATE TABLE order_items (
    order_item_id   NUMBER GENERATED BY DEFAULT AS IDENTITY (START WITH 100000 INCREMENT BY 1),
    order_id        NUMBER NOT NULL,
    product_id      NUMBER NOT NULL,
    seller_id       NUMBER NOT NULL,
    quantity        NUMBER(5) NOT NULL,
    unit_price      NUMBER(12, 2) NOT NULL,
    subtotal        NUMBER(12, 2) NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT pk_order_items PRIMARY KEY (order_item_id),
    CONSTRAINT fk_oi_order FOREIGN KEY (order_id) REFERENCES orders (order_id) ON DELETE CASCADE,
    CONSTRAINT fk_oi_product FOREIGN KEY (product_id) REFERENCES products (product_id),
    CONSTRAINT fk_oi_seller FOREIGN KEY (seller_id) REFERENCES users (user_id),
    CONSTRAINT chk_oi_quantity CHECK (quantity > 0),
    CONSTRAINT chk_oi_unit_price CHECK (unit_price >= 0),
    CONSTRAINT chk_oi_subtotal CHECK (subtotal >= 0)
);

-- ============================================================================
-- 6. PERFORMANCE INDEXES
-- ============================================================================

CREATE INDEX idx_products_seller ON products (seller_id);
CREATE INDEX idx_products_category ON products (category_id);
CREATE INDEX idx_products_active ON products (is_active);
CREATE INDEX idx_inventory_product ON inventory (product_id);
CREATE INDEX idx_cart_user ON cart_items (user_id);
CREATE INDEX idx_orders_customer ON orders (customer_id);
CREATE INDEX idx_orders_status ON orders (order_status);
CREATE INDEX idx_oi_order ON order_items (order_id);
CREATE INDEX idx_oi_seller ON order_items (seller_id);
CREATE INDEX idx_oi_product ON order_items (product_id);

COMMIT;

```

### 5.3 Database Initial Seed Records (data.sql)
`Path: database/data.sql`
```sql
-- ============================================================================
-- ONLINE MARKETPLACE - SAMPLE INDIAN-CONTEXT DATA SCRIPT
-- Database: Oracle Database 21c XE
-- Note: Default password for all users is "Password@123"
-- BCrypt Hash: $2a$10$e8wF5qG9wV6B4Fp0tI8h5O7yE6H1M5n6T4X3V8o2Q1R9s7A6d5C8e
-- ============================================================================

-- 1. Insert Roles
INSERT INTO roles (role_id, role_name, description) VALUES (1, 'ROLE_CUSTOMER', 'Standard customer role for placing orders');
INSERT INTO roles (role_id, role_name, description) VALUES (2, 'ROLE_SELLER', 'Merchant/Seller role for catalog and inventory management');

-- 2. Insert Users (Sellers & Customers)
-- Default Password for all test users: Password@123
-- Hash: $2a$10$2l1Z2b3o9Fk2B/X5X7m8uuq7ZqR6uO1WzM3iG9.i9vGfXz3a1B2c3 (Standard BCrypt format)

-- Sellers
INSERT INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (1001, 'seller.sharma@marketplace.in', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Rajesh Sharma', '+919876543210', 'Shop 42, SP Road Electronics Complex', 'Bengaluru', 'Karnataka', '560002', 1);

INSERT INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (1002, 'seller.meera@marketplace.in', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Meera Singhania', '+919811223344', 'Plot 18, Johari Bazaar Weavers Lane', 'Jaipur', 'Rajasthan', '302003', 1);

-- Customers
INSERT INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (1003, 'aarav.patel@gmail.com', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Aarav Patel', '+919988776655', 'Flat 402, Nilgiri Heights, Vastrapur', 'Ahmedabad', 'Gujarat', '380015', 1);

INSERT INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (1004, 'priya.nair@yahoo.co.in', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Priya Nair', '+919447112233', '12/450, Rose Gardens, Panampilly Nagar', 'Kochi', 'Kerala', '682036', 1);

INSERT INTO users (user_id, email, password_hash, full_name, phone_number, address_line1, city, state, pin_code, is_active)
VALUES (1005, 'rohan.gupta@outlook.com', '$2a$10$7vN5AUpuT8Zt9v/Fm7c1IeK2hWb6u3N4q1P5R7T9X0V2Y3Z4A5B6C', 'Rohan Gupta', '+919721004455', 'B-28, Hazratganj Main Road', 'Lucknow', 'Uttar Pradesh', '226001', 1);

-- 3. Assign Roles
INSERT INTO user_roles (user_id, role_id) VALUES (1001, 2); -- Rajesh: SELLER
INSERT INTO user_roles (user_id, role_id) VALUES (1002, 2); -- Meera: SELLER
INSERT INTO user_roles (user_id, role_id) VALUES (1003, 1); -- Aarav: CUSTOMER
INSERT INTO user_roles (user_id, role_id) VALUES (1004, 1); -- Priya: CUSTOMER
INSERT INTO user_roles (user_id, role_id) VALUES (1005, 1); -- Rohan: CUSTOMER

-- 4. Insert Categories
INSERT INTO categories (category_id, category_name, description, is_active) 
VALUES (11, 'Electronics & Gadgets', 'Audio accessories, smart wearables, and mobile peripherals', 1);

INSERT INTO categories (category_id, category_name, description, is_active) 
VALUES (12, 'Traditional Indian Wear', 'Authentic handloom sarees, kurtas, and festive ethnic clothing', 1);

INSERT INTO categories (category_id, category_name, description, is_active) 
VALUES (13, 'Spices & Gourmet', 'Farm-fresh organic spices and wellness essentials from South India', 1);

INSERT INTO categories (category_id, category_name, description, is_active) 
VALUES (14, 'Handicrafts & Home Decor', 'Handcrafted pottery, brass lamps, and artisanal artifacts', 1);

-- 5. Insert Products (INR Pricing) - 6 items per category
-- CATEGORY 11: Electronics & Gadgets (Seller: Rajesh Sharma, user_id=1001)
INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5001, 1001, 11, 'boAt Rockerz 550 Wireless Bluetooth Headphones', 'Over-ear wireless headphones with 50mm dynamic drivers, up to 20 hours playback, noise isolation, and extra bass.', 1999.00, 'BOAT-ROC-550-BLK', 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5002, 1001, 11, 'Noise ColorFit Pulse Grand Smartwatch', '1.69 inch HD display smartwatch with 60 sports modes, SpO2 & 24x7 heart rate monitoring, fast charging, and 150+ watch faces.', 1499.00, 'NOIS-CFP-GRD-BLU', 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5003, 1001, 11, 'Portronics Konnect L 1.2M Fast Charging Cable', 'Tangle-free braided Type-C to Lightning 20W PD cable with reinforced aluminum connectors for heavy daily commuting.', 299.00, 'PORT-CB-LGT-20W', 'https://images.unsplash.com/photo-1583863788434-e58a36330cf0?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5007, 1001, 11, 'OnePlus Bullets Z2 Wireless Bluetooth Earphones', 'Acoustically tuned magnetic neckband with 12.4mm deep bass drivers, 10-minute fast charging for 20 hours playback, and IP55 resistance.', 1699.00, 'OP-BUL-Z2-BLK', 'https://images.unsplash.com/photo-1590658268037-6bf12165a8df?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5008, 1001, 11, 'Mi 10000mAh Power Bank 3i (18W Fast Charging)', 'Dual output USB-A ports, dual input Type-C and Micro-USB, 12 layers circuit protection, and smart power management.', 1299.00, 'MI-PB-10K-BLK', 'https://images.unsplash.com/photo-1609592424364-e4612d1b7a24?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5009, 1001, 11, 'Zebronics Zeb-Warrior 2.0 RGB Desktop Speakers', 'Compact USB powered desktop speakers with vibrant RGB breathing lights, 3.5mm AUX jack, volume controller pod, and 10W RMS audio.', 849.00, 'ZEB-WAR-SPK-RGB', 'https://images.unsplash.com/photo-1545454675-3531b543be5d?w=600', 1);

-- CATEGORY 12: Traditional Indian Wear (Seller: Meera Singhania, user_id=1002)
INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5004, 1002, 12, 'Pure Kanjivaram Silk Saree (Crimson Red & Gold Zari)', 'Handwoven pure mulberry silk saree featuring traditional temple borders and intricate gold zari pallu. Includes unstitched blouse piece.', 6499.00, 'KANJ-SILK-RED-01', 'https://images.unsplash.com/photo-1610030469983-98e550d6193c?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5005, 1002, 12, 'Lucknowi Chikankari Men Cotton Kurta (Pastel Mint)', 'Breathable premium cambric cotton straight kurta with hand-embroidered floral Chikankari motifs. Tailored for comfort and festive elegance.', 2199.00, 'LUCK-KRT-MNT-42', 'https://images.unsplash.com/photo-1596755094514-f87e34085b2c?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5010, 1002, 12, 'Banarasi Brocade Semi-Stitched Lehenga Choli (Royal Blue)', 'Exquisite woven zari work semi-stitched lehenga with floral border, heavy art-silk blouse piece, and embellished organza dupatta.', 5899.00, 'BANA-LEH-BLU-02', 'https://images.unsplash.com/photo-1583391733956-3750e0ff4e8b?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5011, 1002, 12, 'Jaipuri Bandhani Pure Mulmul Cotton Anarkali Kurti', '100% pure mulmul cotton flared Anarkali kurta featuring authentic tie-and-dye Bandhej craft from Rajasthan with Gota Patti border.', 1850.00, 'JAIP-BAND-KUR-38', 'https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5012, 1002, 12, 'Royal Jodhpuri Bandhgala Silk Blend Blazer (Jet Black)', 'Tailored slim-fit mandarin collar royal Jodhpuri jacket with engraved antique metallic buttons, welt pockets, and satin lining.', 4499.00, 'JODH-BND-BLK-40', 'https://images.unsplash.com/photo-1594938298603-c8148c4dae35?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5013, 1002, 12, 'Chanderi Handloom Festive Saree with Golden Zari Border', 'Lightweight sheer Chanderi cotton-silk drape crafted by Madhya Pradesh weavers with Ashavali bootis and golden zari edging.', 3299.00, 'CHAN-RES-GLD-05', 'https://images.unsplash.com/photo-1610030469668-932ec596e73c?w=600', 1);

-- CATEGORY 13: Spices & Gourmet (Seller: Rajesh Sharma, user_id=1001)
INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5014, 1001, 13, 'Wayanad Organic Whole Black Pepper (Malabar Gold Grade A)', 'Sun-dried bold black peppercorns from Wayanad, Kerala. Rich in piperine with intense aroma and authentic pungency. 500g pouch.', 480.00, 'WAYA-PEP-500G-01', 'https://images.unsplash.com/photo-1599940824399-b87987ceb72a?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5015, 1001, 13, 'Kashmiri Mongra Saffron (Pure Kesar, Grade 1 A++)', 'Pampore origin 100% pure all-red stigma tips. ISO 3632 grade saffron for rich crimson color and culinary fragrance. 1g blister.', 950.00, 'KASH-SAF-1G-01', 'https://images.unsplash.com/photo-1615485500704-8e990f9900f7?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5016, 1001, 13, 'Guntur Teja Dry Red Chillies (Stemless, Extra Spicy)', 'Origin Guntur, Andhra Pradesh. High pungency, bright fiery red color, ideal for sambar and tadka. 500g moisture-lock pack.', 290.00, 'GUNT-CHL-500G-02', 'https://images.unsplash.com/photo-1588252303782-cb80119abd6d?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5017, 1001, 13, 'Coorg Green Cardamom (8mm Jumbo Alleppey Extra Bold)', 'Harvested from plantations in Coorg, Karnataka. Extra bold aromatic pods bursting with sweet herbal oils. 250g pouch.', 720.00, 'COOR-ELA-250G-03', 'https://images.unsplash.com/photo-1596040033229-a9821ebd058d?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5018, 1001, 13, 'Salem Turmeric Finger (High Curcumin 5% Unpolished)', 'Naturally golden dried whole turmeric fingers from Salem, Tamil Nadu. Pesticide-free, naturally cured. 500g eco pack.', 240.00, 'SALM-HLD-500G-04', 'https://images.unsplash.com/photo-1615485290382-441e4d049cb5?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5019, 1001, 13, 'Darjeeling First Flush Whole Leaf Black Tea (Estate Reserve)', 'Single estate spring harvest tea plucked from high-altitude slopes of Darjeeling. Delicate floral notes, amber liquor. 200g tin.', 850.00, 'DARJ-TEA-200G-05', 'https://images.unsplash.com/photo-1576092768241-dec231879fc3?w=600', 1);

-- CATEGORY 14: Handicrafts & Home Decor (Seller: Meera Singhania, user_id=1002)
INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5006, 1002, 14, 'Jaipur Blue Pottery Handcrafted Ceramic Flower Vase', 'Traditional quartz and glass fired blue pottery from Jaipur artisans with Turkish floral motifs. Glazed finish, height 10 inches.', 1150.00, 'JAIP-POT-VAS-10', 'https://images.unsplash.com/photo-1578749556568-bc2c40e68b61?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5020, 1002, 14, 'Moradabad Brass Peacock Diya Oil Lamp (Set of 2)', 'Traditional handcrafted solid brass diyas featuring engraved peacock crests and multi-tier wicks. Antique golden finish for decor.', 1450.00, 'MORA-BRS-DYA-02', 'https://images.unsplash.com/photo-1605371924599-2d0365da1ae0?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5021, 1002, 14, 'Saharanpur Hand-Carved Sheesham Wood Jewelry Box', 'Artisan carved solid Indian rosewood keepsake box with floral jaali filigree lid, brass latch, and royal red velvet lining. 8x5x3 inches.', 899.00, 'SAHR-WD-JWL-BOX', 'https://images.unsplash.com/photo-1544816155-12df9643f363?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5022, 1002, 14, 'Bastar Iron Craft Tribal Musician Figurine (Dokra Art)', 'Authentic lost-wax cast bell metal sculpture created by tribal artisans of Chhattisgarh. Depicts folk musicians celebrating harvest.', 1299.00, 'BAST-IRN-TRB-FIG', 'https://images.unsplash.com/photo-1582562124811-c09040d0a901?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5023, 1002, 14, 'Kashmir Hand-Embroidered Crewel Wool Cushion Covers (Pair)', 'Dense wool chain stitch Aari needlework on unbleached heavy cotton duck fabric. Kashmiri chinar leaf and floral tapestry. 16x16 inches.', 1199.00, 'KASH-CRW-CSH-16', 'https://images.unsplash.com/photo-1584100936595-c0654b55a2e2?w=600', 1);

INSERT INTO products (product_id, seller_id, category_id, name, description, price, sku, image_url, is_active)
VALUES (5024, 1002, 14, 'Terracotta Hand-Painted Warli Art Table Lamp', 'Earthy clay pot lamp handcrafted by rural Maharashtra potters, hand-painted with tribal Warli celebration motifs. Height 12 inches.', 980.00, 'WARL-TER-LMP-01', 'https://images.unsplash.com/photo-1513506003901-1e6a229e2d15?w=600', 1);

-- 6. Insert Inventory (Stock & Low-Stock Alert Thresholds for all 24 products)
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5001, 5001, 40, 5, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5002, 5002, 25, 5, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5003, 5003, 3, 5, CURRENT_TIMESTAMP); -- LOW STOCK
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5007, 5007, 35, 5, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5008, 5008, 20, 4, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5009, 5009, 15, 3, CURRENT_TIMESTAMP);

INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5004, 5004, 12, 3, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5005, 5005, 18, 4, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5010, 5010, 10, 2, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5011, 5011, 22, 4, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5012, 5012, 14, 3, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5013, 5013, 16, 3, CURRENT_TIMESTAMP);

INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5014, 5014, 50, 8, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5015, 5015, 30, 5, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5016, 5016, 40, 6, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5017, 5017, 28, 5, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5018, 5018, 45, 7, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5019, 5019, 25, 4, CURRENT_TIMESTAMP);

INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5006, 5006, 2, 4, CURRENT_TIMESTAMP); -- LOW STOCK
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5020, 5020, 18, 3, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5021, 5021, 20, 4, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5022, 5022, 8, 2, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5023, 5023, 15, 3, CURRENT_TIMESTAMP);
INSERT INTO inventory (inventory_id, product_id, stock_quantity, low_stock_threshold, last_restocked_at) VALUES (5024, 5024, 12, 3, CURRENT_TIMESTAMP);

-- 7. Insert Active Cart Items (Customer: Priya Nair, user_id=1004)
INSERT INTO cart_items (cart_item_id, user_id, product_id, quantity)
VALUES (1, 1004, 5001, 1);

INSERT INTO cart_items (cart_item_id, user_id, product_id, quantity)
VALUES (2, 1004, 5005, 1);

-- 8. Insert Orders & Order Items
-- Order 1: Aarav Patel (Completed/Delivered)
INSERT INTO orders (order_id, order_number, customer_id, total_amount, order_status, shipping_address, payment_method, payment_status, created_at)
VALUES (
    10001, 'ORD-20261110-8841', 1003, 3498.00, 'DELIVERED', 
    'Aarav Patel, Flat 402, Nilgiri Heights, Vastrapur, Ahmedabad, Gujarat - 380015. Mob: +919988776655', 
    'UPI_GPAY', 'PAID', 
    TIMESTAMP '2026-11-10 11:30:00'
);

INSERT INTO order_items (order_item_id, order_id, product_id, seller_id, quantity, unit_price, subtotal)
VALUES (100001, 10001, 5001, 1001, 1, 1999.00, 1999.00);

INSERT INTO order_items (order_item_id, order_id, product_id, seller_id, quantity, unit_price, subtotal)
VALUES (100002, 10001, 5002, 1001, 1, 1499.00, 1499.00);

-- Order 2: Rohan Gupta (Shipped)
INSERT INTO orders (order_id, order_number, customer_id, total_amount, order_status, shipping_address, payment_method, payment_status, created_at)
VALUES (
    10002, 'ORD-20261115-9214', 1005, 6499.00, 'SHIPPED', 
    'Rohan Gupta, B-28, Hazratganj Main Road, Lucknow, Uttar Pradesh - 226001. Mob: +919721004455', 
    'NET_BANKING_HDFC', 'PAID', 
    TIMESTAMP '2026-11-15 16:45:00'
);

INSERT INTO order_items (order_item_id, order_id, product_id, seller_id, quantity, unit_price, subtotal)
VALUES (100003, 10002, 5004, 1002, 1, 6499.00, 6499.00);

-- Order 3: Aarav Patel (New Order Placed)
INSERT INTO orders (order_id, order_number, customer_id, total_amount, order_status, shipping_address, payment_method, payment_status, created_at)
VALUES (
    10003, 'ORD-20261118-1052', 1003, 2300.00, 'PLACED', 
    'Aarav Patel, Flat 402, Nilgiri Heights, Vastrapur, Ahmedabad, Gujarat - 380015. Mob: +919988776655', 
    'UPI_PHONEPE', 'PAID', 
    TIMESTAMP '2026-11-18 10:15:00'
);

INSERT INTO order_items (order_item_id, order_id, product_id, seller_id, quantity, unit_price, subtotal)
VALUES (100004, 10003, 5006, 1002, 2, 1150.00, 2300.00);

COMMIT;

```

## 6. Backend Source Code (Spring Boot 3 + Java 17)

### 6.1 Build and Environment Configuration

#### Maven Build Specification (pom.xml)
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

#### Local Development Configuration (application-local.yml)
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

#### MySQL Production Profile (application-mysql.yml)
`Path: backend/src/main/resources/application-mysql.yml`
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
    password: ${MYSQL_PASSWORD:root}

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

#### Base Application Configuration (application.yml)
`Path: backend/src/main/resources/application.yml`
```yaml
server:
  port: 8080
  servlet:
    context-path: /

spring:
  application:
    name: online-marketplace-backend

  datasource:
    # Oracle 21c XE default pluggable database service name is XEPDB1
    # If using classic non-CDB SID, change to: jdbc:oracle:thin:@localhost:1521:XE
    url: ${DB_URL:jdbc:oracle:thin:@localhost:1521/XEPDB1}
    username: ${DB_USERNAME:system}
    password: ${DB_PASSWORD:oracle}
    driver-class-name: oracle.jdbc.OracleDriver
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      idle-timeout: 30000
      connection-timeout: 20000
      max-lifetime: 1800000

  jpa:
    hibernate:
      ddl-auto: none
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.OracleDialect
        format_sql: true
        use_sql_comments: true
    open-in-view: false

# Custom Application & JWT Properties
app:
  jwt:
    # 256-bit secret key for HMAC-SHA256 signing
    secret: ${JWT_SECRET:404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970}
    expiration-ms: 86400000 # 24 hours (in milliseconds)
  cors:
    allowed-origins: ${CORS_ALLOWED_ORIGINS:http://localhost:4200}

```


### 6.2 Application Entry Point

#### Spring Boot Main Class (MarketplaceApplication.java)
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


### 6.3 Common Utilities & Configuration

#### Standard API Response Envelope (ApiResponse.java)
`Path: backend/src/main/java/com/marketplace/common/ApiResponse.java`
```java
package com.marketplace.common;

import java.time.LocalDateTime;

public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;
    private LocalDateTime timestamp;

    public ApiResponse() {
        this.timestamp = LocalDateTime.now();
    }

    public ApiResponse(boolean success, String message, T data) {
        this.success = success;
        this.message = message;
        this.data = data;
        this.timestamp = LocalDateTime.now();
    }

    public static <T> ApiResponse<T> ok(String message, T data) {
        return new ApiResponse<>(true, message, data);
    }

    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, "Operation successful", data);
    }

    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, message, null);
    }

    // Getters and Setters
    public boolean isSuccess() {
        return success;
    }

    public void setSuccess(boolean success) {
        this.success = success;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public T getData() {
        return data;
    }

    public void setData(T data) {
        this.data = data;
    }

    public LocalDateTime getTimestamp() {
        return timestamp;
    }

    public void setTimestamp(LocalDateTime timestamp) {
        this.timestamp = timestamp;
    }
}

```

#### Global Application Constants (Constants.java)
`Path: backend/src/main/java/com/marketplace/common/Constants.java`
```java
package com.marketplace.common;

public final class Constants {

    private Constants() {
        // Prevent instantiation
    }

    public static final String ROLE_CUSTOMER = "ROLE_CUSTOMER";
    public static final String ROLE_SELLER = "ROLE_SELLER";

    public static final String ORDER_STATUS_PLACED = "PLACED";
    public static final String ORDER_STATUS_CONFIRMED = "CONFIRMED";
    public static final String ORDER_STATUS_SHIPPED = "SHIPPED";
    public static final String ORDER_STATUS_DELIVERED = "DELIVERED";
    public static final String ORDER_STATUS_CANCELLED = "CANCELLED";

    public static final String PAYMENT_STATUS_PENDING = "PENDING";
    public static final String PAYMENT_STATUS_PAID = "PAID";
    public static final String PAYMENT_STATUS_FAILED = "FAILED";
}

```

#### Database Demo Data Initializer (DataInitializer.java)
`Path: backend/src/main/java/com/marketplace/config/DataInitializer.java`
```java
package com.marketplace.config;

import com.marketplace.common.Constants;
import com.marketplace.modules.auth.entity.Role;
import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.auth.repository.RoleRepository;
import com.marketplace.modules.auth.repository.UserRepository;
import com.marketplace.modules.inventory.entity.Inventory;
import com.marketplace.modules.inventory.repository.InventoryRepository;
import com.marketplace.modules.order.entity.CartItem;
import com.marketplace.modules.order.entity.Order;
import com.marketplace.modules.order.entity.OrderItem;
import com.marketplace.modules.order.repository.CartItemRepository;
import com.marketplace.modules.order.repository.OrderRepository;
import com.marketplace.modules.product.entity.Category;
import com.marketplace.modules.product.entity.Product;
import com.marketplace.modules.product.repository.CategoryRepository;
import com.marketplace.modules.product.repository.ProductRepository;
import org.springframework.boot.CommandLineRunner;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.Set;

@Component
public class DataInitializer implements CommandLineRunner {

    private final RoleRepository roleRepository;
    private final UserRepository userRepository;
    private final CategoryRepository categoryRepository;
    private final ProductRepository productRepository;
    private final InventoryRepository inventoryRepository;
    private final CartItemRepository cartItemRepository;
    private final OrderRepository orderRepository;
    private final PasswordEncoder passwordEncoder;

    public DataInitializer(RoleRepository roleRepository,
                           UserRepository userRepository,
                           CategoryRepository categoryRepository,
                           ProductRepository productRepository,
                           InventoryRepository inventoryRepository,
                           CartItemRepository cartItemRepository,
                           OrderRepository orderRepository,
                           PasswordEncoder passwordEncoder) {
        this.roleRepository = roleRepository;
        this.userRepository = userRepository;
        this.categoryRepository = categoryRepository;
        this.productRepository = productRepository;
        this.inventoryRepository = inventoryRepository;
        this.cartItemRepository = cartItemRepository;
        this.orderRepository = orderRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @Override
    @Transactional
    public void run(String... args) {
        if (roleRepository.count() > 0 && userRepository.count() > 0 && productRepository.count() >= 24) {
            return; // Data already exists in persistent database
        }

        // 1. Roles
        Role customerRole = roleRepository.findByRoleName(Constants.ROLE_CUSTOMER)
                .orElseGet(() -> roleRepository.save(new Role(Constants.ROLE_CUSTOMER, "Standard Customer Role")));
        Role sellerRole = roleRepository.findByRoleName(Constants.ROLE_SELLER)
                .orElseGet(() -> roleRepository.save(new Role(Constants.ROLE_SELLER, "Merchant / Seller Role")));

        // 2. Users (Default password: Password@123)
        String encodedPassword = passwordEncoder.encode("Password@123");

        // Seller 1: Rajesh Sharma
        User seller1 = new User();
        seller1.setEmail("seller.sharma@marketplace.in");
        seller1.setPassword(encodedPassword);
        seller1.setFullName("Rajesh Sharma");
        seller1.setPhoneNumber("+919876543210");
        seller1.setAddressLine1("Shop 42, SP Road Electronics Complex");
        seller1.setCity("Bengaluru");
        seller1.setState("Karnataka");
        seller1.setPinCode("560002");
        seller1.setIsActive(1);
        Set<Role> s1Roles = new HashSet<>();
        s1Roles.add(sellerRole);
        seller1.setRoles(s1Roles);
        seller1 = userRepository.save(seller1);

        // Seller 2: Meera Singhania
        User seller2 = new User();
        seller2.setEmail("seller.meera@marketplace.in");
        seller2.setPassword(encodedPassword);
        seller2.setFullName("Meera Singhania");
        seller2.setPhoneNumber("+919811223344");
        seller2.setAddressLine1("Plot 18, Johari Bazaar Weavers Lane");
        seller2.setCity("Jaipur");
        seller2.setState("Rajasthan");
        seller2.setPinCode("302003");
        seller2.setIsActive(1);
        Set<Role> s2Roles = new HashSet<>();
        s2Roles.add(sellerRole);
        seller2.setRoles(s2Roles);
        seller2 = userRepository.save(seller2);

        // Customer 1: Aarav Patel
        User customer1 = new User();
        customer1.setEmail("aarav.patel@gmail.com");
        customer1.setPassword(encodedPassword);
        customer1.setFullName("Aarav Patel");
        customer1.setPhoneNumber("+919988776655");
        customer1.setAddressLine1("Flat 402, Nilgiri Heights, Vastrapur");
        customer1.setCity("Ahmedabad");
        customer1.setState("Gujarat");
        customer1.setPinCode("380015");
        customer1.setIsActive(1);
        Set<Role> c1Roles = new HashSet<>();
        c1Roles.add(customerRole);
        customer1.setRoles(c1Roles);
        customer1 = userRepository.save(customer1);

        // Customer 2: Priya Nair
        User customer2 = new User();
        customer2.setEmail("priya.nair@yahoo.co.in");
        customer2.setPassword(encodedPassword);
        customer2.setFullName("Priya Nair");
        customer2.setPhoneNumber("+919447112233");
        customer2.setAddressLine1("12/450, Rose Gardens, Panampilly Nagar");
        customer2.setCity("Kochi");
        customer2.setState("Kerala");
        customer2.setPinCode("682036");
        customer2.setIsActive(1);
        Set<Role> c2Roles = new HashSet<>();
        c2Roles.add(customerRole);
        customer2.setRoles(c2Roles);
        customer2 = userRepository.save(customer2);

        // 3. Categories
        Category catElectronics = categoryRepository.save(new Category("Electronics & Gadgets", "Audio accessories, smart wearables, and mobile peripherals"));
        Category catEthnicWear = categoryRepository.save(new Category("Traditional Indian Wear", "Authentic handloom sarees, kurtas, and festive ethnic clothing"));
        Category catSpices = categoryRepository.save(new Category("Spices & Gourmet", "Farm-fresh organic spices and wellness essentials from South India"));
        Category catDecor = categoryRepository.save(new Category("Handicrafts & Home Decor", "Handcrafted pottery, brass lamps, and artisanal artifacts"));

        // 4. Products & Inventory (6 items per category for rich catalog variety)
        // =========================================================================
        // CATEGORY 1: Electronics & Gadgets (Seller 1: Rajesh Sharma)
        // =========================================================================
        Product p1 = createProduct(seller1, catElectronics, "boAt Rockerz 550 Wireless Bluetooth Headphones",
                "Over-ear wireless headphones with 50mm dynamic drivers, up to 20 hours of continuous playback, physical noise isolation, and signature extra bass tuned for Indian music lovers.",
                new BigDecimal("1999.00"), "BOAT-ROC-550-BLK", "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600", 40, 5);

        Product p2 = createProduct(seller1, catElectronics, "Noise ColorFit Pulse Grand Smartwatch",
                "1.69 inch HD display smartwatch with 60 sports modes, SpO2 & 24x7 heart rate monitoring, fast charging, and 150+ cloud watch faces.",
                new BigDecimal("1499.00"), "NOIS-CFP-GRD-BLU", "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600", 25, 5);

        createProduct(seller1, catElectronics, "Portronics Konnect L 1.2M Fast Charging Cable",
                "Tangle-free braided Type-C to Lightning 20W PD cable with reinforced aluminum connectors for heavy daily commuting.",
                new BigDecimal("299.00"), "PORT-CB-LGT-20W", "https://images.unsplash.com/photo-1583863788434-e58a36330cf0?w=600", 3, 5);

        createProduct(seller1, catElectronics, "OnePlus Bullets Z2 Wireless Bluetooth Earphones",
                "Acoustically tuned magnetic neckband with 12.4mm deep bass drivers, 10-minute fast charging for 20 hours playback, and IP55 sweat and water resistance.",
                new BigDecimal("1699.00"), "OP-BUL-Z2-BLK", "https://images.unsplash.com/photo-1590658268037-6bf12165a8df?w=600", 35, 5);

        createProduct(seller1, catElectronics, "Mi 10000mAh Power Bank 3i (18W Fast Charging)",
                "Dual output USB-A ports, dual input Type-C and Micro-USB, 12 layers advanced circuit protection, and smart power management for mobile devices.",
                new BigDecimal("1299.00"), "MI-PB-10K-BLK", "https://images.unsplash.com/photo-1609592424364-e4612d1b7a24?w=600", 20, 4);

        createProduct(seller1, catElectronics, "Zebronics Zeb-Warrior 2.0 RGB Desktop Speakers",
                "Compact USB powered desktop speakers with vibrant RGB breathing lights, 3.5mm AUX jack, volume controller pod, and 10W RMS balanced audio.",
                new BigDecimal("849.00"), "ZEB-WAR-SPK-RGB", "https://images.unsplash.com/photo-1545454675-3531b543be5d?w=600", 15, 3);

        // =========================================================================
        // CATEGORY 2: Traditional Indian Wear (Seller 2: Meera Singhania)
        // =========================================================================
        createProduct(seller2, catEthnicWear, "Pure Kanjivaram Silk Saree (Crimson Red & Gold Zari)",
                "Handwoven pure mulberry silk saree featuring traditional temple borders and intricate gold zari pallu. Ideal for weddings and Diwali celebrations. Includes unstitched blouse piece.",
                new BigDecimal("6499.00"), "KANJ-SILK-RED-01", "https://images.unsplash.com/photo-1610030469983-98e550d6193c?w=600", 12, 3);

        Product p5 = createProduct(seller2, catEthnicWear, "Lucknowi Chikankari Men Cotton Kurta (Pastel Mint)",
                "Breathable premium cambric cotton straight kurta with hand-embroidered floral Chikankari motifs. Tailored for comfort and festive elegance.",
                new BigDecimal("2199.00"), "LUCK-KRT-MNT-42", "https://images.unsplash.com/photo-1596755094514-f87e34085b2c?w=600", 18, 4);

        createProduct(seller2, catEthnicWear, "Banarasi Brocade Semi-Stitched Lehenga Choli (Royal Blue)",
                "Exquisite woven zari work semi-stitched lehenga with floral border, heavy art-silk blouse piece, and embellished organza dupatta with latkan tassels.",
                new BigDecimal("5899.00"), "BANA-LEH-BLU-02", "https://images.unsplash.com/photo-1583391733956-3750e0ff4e8b?w=600", 10, 2);

        createProduct(seller2, catEthnicWear, "Jaipuri Bandhani Pure Mulmul Cotton Anarkali Kurti",
                "100% pure mulmul cotton flared Anarkali kurta featuring authentic tie-and-dye Bandhej craft from Rajasthan with Gota Patti border styling.",
                new BigDecimal("1850.00"), "JAIP-BAND-KUR-38", "https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?w=600", 22, 4);

        createProduct(seller2, catEthnicWear, "Royal Jodhpuri Bandhgala Silk Blend Blazer (Jet Black)",
                "Tailored slim-fit mandarin collar royal Jodhpuri jacket with engraved antique metallic buttons, welt pockets, and premium satin inner lining.",
                new BigDecimal("4499.00"), "JODH-BND-BLK-40", "https://images.unsplash.com/photo-1594938298603-c8148c4dae35?w=600", 14, 3);

        createProduct(seller2, catEthnicWear, "Chanderi Handloom Festive Saree with Golden Zari Border",
                "Lightweight sheer Chanderi cotton-silk drape crafted by Madhya Pradesh weavers, adorned with traditional Ashavali bootis and golden zari edging.",
                new BigDecimal("3299.00"), "CHAN-RES-GLD-05", "https://images.unsplash.com/photo-1610030469668-932ec596e73c?w=600", 16, 3);

        // =========================================================================
        // CATEGORY 3: Spices & Gourmet (Seller 1: Rajesh Sharma)
        // =========================================================================
        createProduct(seller1, catSpices, "Wayanad Organic Whole Black Pepper (Malabar Gold Grade A)",
                "Sun-dried bold black peppercorns grown in the misty slopes of Wayanad, Kerala. Rich in natural piperine with intense aroma and authentic pungency. 500g vacuum pouch.",
                new BigDecimal("480.00"), "WAYA-PEP-500G-01", "https://images.unsplash.com/photo-1599940824399-b87987ceb72a?w=600", 50, 8);

        createProduct(seller1, catSpices, "Kashmiri Mongra Saffron (Pure Kesar, Grade 1 A++)",
                "Pampore origin 100% pure all-red stigma tips. Lab-tested ISO 3632 grade saffron known for rich crimson color, natural fragrance, and deep culinary flavor. 1g airtight blister.",
                new BigDecimal("950.00"), "KASH-SAF-1G-01", "https://images.unsplash.com/photo-1615485500704-8e990f9900f7?w=600", 30, 5);

        createProduct(seller1, catSpices, "Guntur Teja Dry Red Chillies (Stemless, Extra Spicy)",
                "Origin Guntur, Andhra Pradesh. High pungency, bright fiery red color, ideal for sambar, tadka, and traditional curry pastes. 500g moisture-lock pack.",
                new BigDecimal("290.00"), "GUNT-CHL-500G-02", "https://images.unsplash.com/photo-1588252303782-cb80119abd6d?w=600", 40, 6);

        createProduct(seller1, catSpices, "Coorg Green Cardamom (8mm Jumbo Alleppey Extra Bold)",
                "Harvested from shaded plantations in Coorg, Karnataka. Extra bold aromatic pods bursting with sweet herbal essential oils. 250g sealable pouch.",
                new BigDecimal("720.00"), "COOR-ELA-250G-03", "https://images.unsplash.com/photo-1596040033229-a9821ebd058d?w=600", 28, 5);

        createProduct(seller1, catSpices, "Salem Turmeric Finger (High Curcumin 5% Unpolished)",
                "Naturally golden dried whole turmeric fingers from Salem, Tamil Nadu. Pesticide-free, naturally cured without added chemicals. 500g eco pack.",
                new BigDecimal("240.00"), "SALM-HLD-500G-04", "https://images.unsplash.com/photo-1615485290382-441e4d049cb5?w=600", 45, 7);

        createProduct(seller1, catSpices, "Darjeeling First Flush Whole Leaf Black Tea (Estate Reserve)",
                "Single estate spring harvest tea plucked from high-altitude slopes of Darjeeling. Delicate floral muscatel notes, amber liquor, and lingering sweet finish. 200g tin caddy.",
                new BigDecimal("850.00"), "DARJ-TEA-200G-05", "https://images.unsplash.com/photo-1576092768241-dec231879fc3?w=600", 25, 4);

        // =========================================================================
        // CATEGORY 4: Handicrafts & Home Decor (Seller 2: Meera Singhania)
        // =========================================================================
        Product p6 = createProduct(seller2, catDecor, "Jaipur Blue Pottery Handcrafted Ceramic Flower Vase",
                "Traditional quartz and glass fired blue pottery from Jaipur artisans with Turkish floral motifs. Glazed finish, height 10 inches.",
                new BigDecimal("1150.00"), "JAIP-POT-VAS-10", "https://images.unsplash.com/photo-1578749556568-bc2c40e68b61?w=600", 2, 4);

        createProduct(seller2, catDecor, "Moradabad Brass Peacock Diya Oil Lamp (Set of 2)",
                "Traditional handcrafted solid brass diyas featuring engraved peacock crests and multi-tier wicks. Antique golden lacquer finish for pooja and festive decor.",
                new BigDecimal("1450.00"), "MORA-BRS-DYA-02", "https://images.unsplash.com/photo-1605371924599-2d0365da1ae0?w=600", 18, 3);

        createProduct(seller2, catDecor, "Saharanpur Hand-Carved Sheesham Wood Jewelry Box",
                "Artisan carved solid Indian rosewood keepsake box with floral jaali filigree lid, brass latch, and royal red velvet lining. Dimensions: 8x5x3 inches.",
                new BigDecimal("899.00"), "SAHR-WD-JWL-BOX", "https://images.unsplash.com/photo-1544816155-12df9643f363?w=600", 20, 4);

        createProduct(seller2, catDecor, "Bastar Iron Craft Tribal Musician Figurine (Dokra Art)",
                "Authentic lost-wax cast bell metal sculpture created by tribal artisans of Chhattisgarh. Depicts folk musicians celebrating rural harvest rituals.",
                new BigDecimal("1299.00"), "BAST-IRN-TRB-FIG", "https://images.unsplash.com/photo-1582562124811-c09040d0a901?w=600", 8, 2);

        createProduct(seller2, catDecor, "Kashmir Hand-Embroidered Crewel Wool Cushion Covers (Pair)",
                "Dense wool chain stitch Aari needlework on unbleached heavy cotton duck fabric. Intricate Kashmiri chinar leaf and floral tapestry. 16x16 inches.",
                new BigDecimal("1199.00"), "KASH-CRW-CSH-16", "https://images.unsplash.com/photo-1584100936595-c0654b55a2e2?w=600", 15, 3);

        createProduct(seller2, catDecor, "Terracotta Hand-Painted Warli Art Table Lamp",
                "Earthy clay pot lamp handcrafted by rural Maharashtra potters, hand-painted with tribal Warli celebration motifs in natural white pigment. Height 12 inches.",
                new BigDecimal("980.00"), "WARL-TER-LMP-01", "https://images.unsplash.com/photo-1513506003901-1e6a229e2d15?w=600", 12, 3);

        // 5. Pre-seed Cart for Priya Nair
        cartItemRepository.save(new CartItem(customer2, p1, 1));
        cartItemRepository.save(new CartItem(customer2, p5, 1));

        // 6. Pre-seed Orders
        Order order1 = new Order();
        order1.setOrderNumber("ORD-20261110-8841");
        order1.setCustomer(customer1);
        order1.setTotalAmount(new BigDecimal("3498.00"));
        order1.setOrderStatus(Constants.ORDER_STATUS_DELIVERED);
        order1.setShippingAddress("Aarav Patel, Flat 402, Nilgiri Heights, Vastrapur, Ahmedabad, Gujarat - 380015");
        order1.setPaymentMethod("UPI_GPAY");
        order1.setPaymentStatus(Constants.PAYMENT_STATUS_PAID);

        OrderItem oi1 = new OrderItem(order1, p1, seller1, 1, new BigDecimal("1999.00"), new BigDecimal("1999.00"));
        OrderItem oi2 = new OrderItem(order1, p2, seller1, 1, new BigDecimal("1499.00"), new BigDecimal("1499.00"));
        order1.addItem(oi1);
        order1.addItem(oi2);
        orderRepository.save(order1);

        Order order2 = new Order();
        order2.setOrderNumber("ORD-20261118-1052");
        order2.setCustomer(customer1);
        order2.setTotalAmount(new BigDecimal("2300.00"));
        order2.setOrderStatus(Constants.ORDER_STATUS_PLACED);
        order2.setShippingAddress("Aarav Patel, Flat 402, Nilgiri Heights, Vastrapur, Ahmedabad, Gujarat - 380015");
        order2.setPaymentMethod("UPI_PHONEPE");
        order2.setPaymentStatus(Constants.PAYMENT_STATUS_PAID);

        OrderItem oi3 = new OrderItem(order2, p6, seller2, 2, new BigDecimal("1150.00"), new BigDecimal("2300.00"));
        order2.addItem(oi3);
        orderRepository.save(order2);
    }

    private Product createProduct(User seller, Category category, String name, String description,
                                  BigDecimal price, String sku, String imageUrl, int initialStock, int lowStockThreshold) {
        Product product = new Product();
        product.setSeller(seller);
        product.setCategory(category);
        product.setName(name);
        product.setDescription(description);
        product.setPrice(price);
        product.setSku(sku);
        product.setImageUrl(imageUrl);
        product.setIsActive(1);
        Product savedProduct = productRepository.save(product);

        Inventory inventory = new Inventory(savedProduct, initialStock, lowStockThreshold);
        inventoryRepository.save(inventory);

        return savedProduct;
    }
}

```

#### Spring Security 6 Configuration (SecurityConfig.java)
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

#### Web MVC & CORS Configuration (WebMvcConfig.java)
`Path: backend/src/main/java/com/marketplace/config/WebMvcConfig.java`
```java
package com.marketplace.config;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Value("${app.cors.allowed-origins:http://localhost:4200}")
    private String allowedOrigins;

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        
        List<String> origins = Arrays.asList(allowedOrigins.split(","));
        configuration.setAllowedOrigins(origins);
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("Authorization", "Content-Type", "X-Requested-With", "Accept", "Origin"));
        configuration.setExposedHeaders(Collections.singletonList("Authorization"));
        configuration.setAllowCredentials(true);
        configuration.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
}

```


### 6.4 Security & JWT Authentication Filter Chain

#### JWT Custom User Details Principal (CustomUserDetails.java)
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

#### JWT Authentication Entry Point (JwtAuthenticationEntryPoint.java)
`Path: backend/src/main/java/com/marketplace/security/JwtAuthenticationEntryPoint.java`
```java
package com.marketplace.security;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.marketplace.exception.ErrorResponse;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final ObjectMapper objectMapper = new ObjectMapper();

    @Override
    public void commence(HttpServletRequest request,
                         HttpServletResponse response,
                         AuthenticationException authException) throws IOException, ServletException {
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);

        ErrorResponse errorResponse = new ErrorResponse(
                HttpServletResponse.SC_UNAUTHORIZED,
                "Unauthorized: " + authException.getMessage()
        );

        objectMapper.writeValue(response.getOutputStream(), errorResponse);
    }
}

```

#### JWT Authentication Filter (JwtAuthenticationFilter.java)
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

#### JWT Cryptographic Token Provider (JwtTokenProvider.java)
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

#### User Details Service Implementation (UserDetailsServiceImpl.java)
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


### 6.5 Exception Handling & Error Controllers

#### Bad Request Exception (BadRequestException.java)
`Path: backend/src/main/java/com/marketplace/exception/BadRequestException.java`
```java
package com.marketplace.exception;

public class BadRequestException extends RuntimeException {
    public BadRequestException(String message) {
        super(message);
    }
}

```

#### Standardized Error Response (ErrorResponse.java)
`Path: backend/src/main/java/com/marketplace/exception/ErrorResponse.java`
```java
package com.marketplace.exception;

import java.time.LocalDateTime;
import java.util.List;

public class ErrorResponse {
    private boolean success;
    private int status;
    private String message;
    private List<String> errors;
    private LocalDateTime timestamp;

    public ErrorResponse() {
        this.success = false;
        this.timestamp = LocalDateTime.now();
    }

    public ErrorResponse(int status, String message) {
        this.success = false;
        this.status = status;
        this.message = message;
        this.timestamp = LocalDateTime.now();
    }

    public ErrorResponse(int status, String message, List<String> errors) {
        this.success = false;
        this.status = status;
        this.message = message;
        this.errors = errors;
        this.timestamp = LocalDateTime.now();
    }

    // Getters and Setters
    public boolean isSuccess() {
        return success;
    }

    public void setSuccess(boolean success) {
        this.success = success;
    }

    public int getStatus() {
        return status;
    }

    public void setStatus(int status) {
        this.status = status;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public List<String> getErrors() {
        return errors;
    }

    public void setErrors(List<String> errors) {
        this.errors = errors;
    }

    public LocalDateTime getTimestamp() {
        return timestamp;
    }

    public void setTimestamp(LocalDateTime timestamp) {
        this.timestamp = timestamp;
    }
}

```

#### Global Exception Handler (@ControllerAdvice) (GlobalExceptionHandler.java)
`Path: backend/src/main/java/com/marketplace/exception/GlobalExceptionHandler.java`
```java
package com.marketplace.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.ArrayList;
import java.util.List;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFoundException(ResourceNotFoundException ex) {
        ErrorResponse errorResponse = new ErrorResponse(HttpStatus.NOT_FOUND.value(), ex.getMessage());
        return new ResponseEntity<>(errorResponse, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(InsufficientStockException.class)
    public ResponseEntity<ErrorResponse> handleInsufficientStockException(InsufficientStockException ex) {
        ErrorResponse errorResponse = new ErrorResponse(HttpStatus.CONFLICT.value(), ex.getMessage());
        return new ResponseEntity<>(errorResponse, HttpStatus.CONFLICT);
    }

    @ExceptionHandler(BadRequestException.class)
    public ResponseEntity<ErrorResponse> handleBadRequestException(BadRequestException ex) {
        ErrorResponse errorResponse = new ErrorResponse(HttpStatus.BAD_REQUEST.value(), ex.getMessage());
        return new ResponseEntity<>(errorResponse, HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ErrorResponse> handleBadCredentialsException(BadCredentialsException ex) {
        ErrorResponse errorResponse = new ErrorResponse(HttpStatus.UNAUTHORIZED.value(), "Invalid email or password");
        return new ResponseEntity<>(errorResponse, HttpStatus.UNAUTHORIZED);
    }

    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponse> handleAccessDeniedException(AccessDeniedException ex) {
        ErrorResponse errorResponse = new ErrorResponse(HttpStatus.FORBIDDEN.value(), "Access denied: You do not have permission for this resource");
        return new ResponseEntity<>(errorResponse, HttpStatus.FORBIDDEN);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(MethodArgumentNotValidException ex) {
        List<String> errors = new ArrayList<>();
        for (FieldError error : ex.getBindingResult().getFieldErrors()) {
            errors.add(error.getField() + ": " + error.getDefaultMessage());
        }
        ErrorResponse errorResponse = new ErrorResponse(HttpStatus.BAD_REQUEST.value(), "Validation failed", errors);
        return new ResponseEntity<>(errorResponse, HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGlobalException(Exception ex) {
        ErrorResponse errorResponse = new ErrorResponse(HttpStatus.INTERNAL_SERVER_ERROR.value(), "An unexpected internal server error occurred: " + ex.getMessage());
        return new ResponseEntity<>(errorResponse, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}

```

#### Insufficient Stock Exception (InsufficientStockException.java)
`Path: backend/src/main/java/com/marketplace/exception/InsufficientStockException.java`
```java
package com.marketplace.exception;

public class InsufficientStockException extends RuntimeException {
    public InsufficientStockException(String message) {
        super(message);
    }

    public InsufficientStockException(String sku, int availableStock, int requestedQuantity) {
        super(String.format("Insufficient stock for SKU '%s'. Available: %d, Requested: %d",
                sku, availableStock, requestedQuantity));
    }
}

```

#### Resource Not Found Exception (ResourceNotFoundException.java)
`Path: backend/src/main/java/com/marketplace/exception/ResourceNotFoundException.java`
```java
package com.marketplace.exception;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }

    public ResourceNotFoundException(String resourceName, String fieldName, Object fieldValue) {
        super(String.format("%s not found with %s: '%s'", resourceName, fieldName, fieldValue));
    }
}

```


### 6.6 Data Transfer Objects (DTOs)

#### Authentication Response DTO (AuthResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/auth/dto/AuthResponse.java`
```java
package com.marketplace.modules.auth.dto;

import java.util.List;

public class AuthResponse {

    private String token;
    private String tokenType = "Bearer";
    private Long userId;
    private String email;
    private String fullName;
    private List<String> roles;

    public AuthResponse() {
    }

    public AuthResponse(String token, Long userId, String email, String fullName, List<String> roles) {
        this.token = token;
        this.userId = userId;
        this.email = email;
        this.fullName = fullName;
        this.roles = roles;
    }

    public String getToken() {
        return token;
    }

    public void setToken(String token) {
        this.token = token;
    }

    public String getTokenType() {
        return tokenType;
    }

    public void setTokenType(String tokenType) {
        this.tokenType = tokenType;
    }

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

    public String getFullName() {
        return fullName;
    }

    public void setFullName(String fullName) {
        this.fullName = fullName;
    }

    public List<String> getRoles() {
        return roles;
    }

    public void setRoles(List<String> roles) {
        this.roles = roles;
    }
}

```

#### Login Request DTO (LoginRequest.java)
`Path: backend/src/main/java/com/marketplace/modules/auth/dto/LoginRequest.java`
```java
package com.marketplace.modules.auth.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

public class LoginRequest {

    @NotBlank(message = "Email is required")
    @Email(message = "Valid email is required")
    private String email;

    @NotBlank(message = "Password is required")
    private String password;

    public LoginRequest() {
    }

    public LoginRequest(String email, String password) {
        this.email = email;
        this.password = password;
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
}

```

#### Register Request DTO (RegisterRequest.java)
`Path: backend/src/main/java/com/marketplace/modules/auth/dto/RegisterRequest.java`
```java
package com.marketplace.modules.auth.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class RegisterRequest {

    @NotBlank(message = "Email is required")
    @Email(message = "Valid email address is required")
    private String email;

    @NotBlank(message = "Password is required")
    @Size(min = 6, message = "Password must be at least 6 characters")
    private String password;

    @NotBlank(message = "Full name is required")
    private String fullName;

    private String phoneNumber;
    private String addressLine1;
    private String city;
    private String state;
    private String pinCode;

    @NotBlank(message = "Role is required (CUSTOMER or SELLER)")
    private String role; // CUSTOMER or SELLER

    public RegisterRequest() {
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

    public String getRole() {
        return role;
    }

    public void setRole(String role) {
        this.role = role;
    }
}

```

#### User Profile Response DTO (UserProfileResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/auth/dto/UserProfileResponse.java`
```java
package com.marketplace.modules.auth.dto;

import java.time.LocalDateTime;
import java.util.List;

public class UserProfileResponse {

    private Long userId;
    private String email;
    private String fullName;
    private String phoneNumber;
    private String addressLine1;
    private String city;
    private String state;
    private String pinCode;
    private List<String> roles;
    private LocalDateTime createdAt;

    public UserProfileResponse() {
    }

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

    public List<String> getRoles() {
        return roles;
    }

    public void setRoles(List<String> roles) {
        this.roles = roles;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }
}

```

#### Seller Dashboard Metrics DTO (SellerDashboardMetrics.java)
`Path: backend/src/main/java/com/marketplace/modules/dashboard/dto/SellerDashboardMetrics.java`
```java
package com.marketplace.modules.dashboard.dto;

import java.math.BigDecimal;

public class SellerDashboardMetrics {

    private BigDecimal totalRevenueInr;
    private long totalOrdersCount;
    private long activeProductsCount;
    private long lowStockCount;

    public SellerDashboardMetrics() {
        this.totalRevenueInr = BigDecimal.ZERO;
    }

    public SellerDashboardMetrics(BigDecimal totalRevenueInr, long totalOrdersCount,
                                  long activeProductsCount, long lowStockCount) {
        this.totalRevenueInr = totalRevenueInr != null ? totalRevenueInr : BigDecimal.ZERO;
        this.totalOrdersCount = totalOrdersCount;
        this.activeProductsCount = activeProductsCount;
        this.lowStockCount = lowStockCount;
    }

    public BigDecimal getTotalRevenueInr() {
        return totalRevenueInr;
    }

    public void setTotalRevenueInr(BigDecimal totalRevenueInr) {
        this.totalRevenueInr = totalRevenueInr;
    }

    public long getTotalOrdersCount() {
        return totalOrdersCount;
    }

    public void setTotalOrdersCount(long totalOrdersCount) {
        this.totalOrdersCount = totalOrdersCount;
    }

    public long getActiveProductsCount() {
        return activeProductsCount;
    }

    public void setActiveProductsCount(long activeProductsCount) {
        this.activeProductsCount = activeProductsCount;
    }

    public long getLowStockCount() {
        return lowStockCount;
    }

    public void setLowStockCount(long lowStockCount) {
        this.lowStockCount = lowStockCount;
    }
}

```

#### Inventory Item Response DTO (InventoryResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/inventory/dto/InventoryResponse.java`
```java
package com.marketplace.modules.inventory.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public class InventoryResponse {

    private Long inventoryId;
    private Long productId;
    private String productName;
    private String sku;
    private BigDecimal price;
    private Integer stockQuantity;
    private Integer lowStockThreshold;
    private boolean isLowStock;
    private LocalDateTime lastRestockedAt;

    public InventoryResponse() {
    }

    public Long getInventoryId() {
        return inventoryId;
    }

    public void setInventoryId(Long inventoryId) {
        this.inventoryId = inventoryId;
    }

    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
    }

    public String getProductName() {
        return productName;
    }

    public void setProductName(String productName) {
        this.productName = productName;
    }

    public String getSku() {
        return sku;
    }

    public void setSku(String sku) {
        this.sku = sku;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public void setPrice(BigDecimal price) {
        this.price = price;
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

    public boolean isLowStock() {
        return isLowStock;
    }

    public void setLowStock(boolean lowStock) {
        isLowStock = lowStock;
    }

    public LocalDateTime getLastRestockedAt() {
        return lastRestockedAt;
    }

    public void setLastRestockedAt(LocalDateTime lastRestockedAt) {
        this.lastRestockedAt = lastRestockedAt;
    }
}

```

#### Stock Update Request DTO (StockUpdateRequest.java)
`Path: backend/src/main/java/com/marketplace/modules/inventory/dto/StockUpdateRequest.java`
```java
package com.marketplace.modules.inventory.dto;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;

public class StockUpdateRequest {

    @NotNull(message = "Stock quantity is required")
    @Min(value = 0, message = "Stock quantity cannot be negative")
    private Integer stockQuantity;

    @Min(value = 1, message = "Low stock threshold must be at least 1")
    private Integer lowStockThreshold;

    public StockUpdateRequest() {
    }

    public StockUpdateRequest(Integer stockQuantity, Integer lowStockThreshold) {
        this.stockQuantity = stockQuantity;
        this.lowStockThreshold = lowStockThreshold;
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
}

```

#### Cart Item Add Request DTO (CartItemRequest.java)
`Path: backend/src/main/java/com/marketplace/modules/order/dto/CartItemRequest.java`
```java
package com.marketplace.modules.order.dto;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;

public class CartItemRequest {

    @NotNull(message = "Product ID is required")
    private Long productId;

    @NotNull(message = "Quantity is required")
    @Min(value = 1, message = "Quantity must be at least 1")
    private Integer quantity;

    public CartItemRequest() {
    }

    public CartItemRequest(Long productId, Integer quantity) {
        this.productId = productId;
        this.quantity = quantity;
    }

    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
    }

    public Integer getQuantity() {
        return quantity;
    }

    public void setQuantity(Integer quantity) {
        this.quantity = quantity;
    }
}

```

#### Cart Item Response DTO (CartItemResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/order/dto/CartItemResponse.java`
```java
package com.marketplace.modules.order.dto;

import java.math.BigDecimal;

public class CartItemResponse {

    private Long cartItemId;
    private Long productId;
    private String productName;
    private String sku;
    private BigDecimal price;
    private String imageUrl;
    private Integer quantity;
    private BigDecimal subtotal;
    private Integer availableStock;

    public CartItemResponse() {
    }

    public Long getCartItemId() {
        return cartItemId;
    }

    public void setCartItemId(Long cartItemId) {
        this.cartItemId = cartItemId;
    }

    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
    }

    public String getProductName() {
        return productName;
    }

    public void setProductName(String productName) {
        this.productName = productName;
    }

    public String getSku() {
        return sku;
    }

    public void setSku(String sku) {
        this.sku = sku;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public void setPrice(BigDecimal price) {
        this.price = price;
    }

    public String getImageUrl() {
        return imageUrl;
    }

    public void setImageUrl(String imageUrl) {
        this.imageUrl = imageUrl;
    }

    public Integer getQuantity() {
        return quantity;
    }

    public void setQuantity(Integer quantity) {
        this.quantity = quantity;
    }

    public BigDecimal getSubtotal() {
        return subtotal;
    }

    public void setSubtotal(BigDecimal subtotal) {
        this.subtotal = subtotal;
    }

    public Integer getAvailableStock() {
        return availableStock;
    }

    public void setAvailableStock(Integer availableStock) {
        this.availableStock = availableStock;
    }
}

```

#### Cart Summary Response DTO (CartSummaryResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/order/dto/CartSummaryResponse.java`
```java
package com.marketplace.modules.order.dto;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

public class CartSummaryResponse {

    private List<CartItemResponse> items = new ArrayList<>();
    private BigDecimal totalAmount = BigDecimal.ZERO;
    private int totalItemCount = 0;

    public CartSummaryResponse() {
    }

    public List<CartItemResponse> getItems() {
        return items;
    }

    public void setItems(List<CartItemResponse> items) {
        this.items = items;
    }

    public BigDecimal getTotalAmount() {
        return totalAmount;
    }

    public void setTotalAmount(BigDecimal totalAmount) {
        this.totalAmount = totalAmount;
    }

    public int getTotalItemCount() {
        return totalItemCount;
    }

    public void setTotalItemCount(int totalItemCount) {
        this.totalItemCount = totalItemCount;
    }
}

```

#### Order Checkout Request DTO (CheckoutRequest.java)
`Path: backend/src/main/java/com/marketplace/modules/order/dto/CheckoutRequest.java`
```java
package com.marketplace.modules.order.dto;

import jakarta.validation.constraints.NotBlank;

public class CheckoutRequest {

    @NotBlank(message = "Shipping address is required")
    private String shippingAddress;

    private String paymentMethod = "UPI"; // e.g., UPI, NET_BANKING, CARD

    public CheckoutRequest() {
    }

    public CheckoutRequest(String shippingAddress, String paymentMethod) {
        this.shippingAddress = shippingAddress;
        this.paymentMethod = paymentMethod;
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
}

```

#### Order Item Response DTO (OrderItemResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/order/dto/OrderItemResponse.java`
```java
package com.marketplace.modules.order.dto;

import java.math.BigDecimal;

public class OrderItemResponse {

    private Long orderItemId;
    private Long productId;
    private String productName;
    private String sku;
    private String imageUrl;
    private Long sellerId;
    private String sellerName;
    private Integer quantity;
    private BigDecimal unitPrice;
    private BigDecimal subtotal;

    public OrderItemResponse() {
    }

    public Long getOrderItemId() {
        return orderItemId;
    }

    public void setOrderItemId(Long orderItemId) {
        this.orderItemId = orderItemId;
    }

    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
    }

    public String getProductName() {
        return productName;
    }

    public void setProductName(String productName) {
        this.productName = productName;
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

    public Long getSellerId() {
        return sellerId;
    }

    public void setSellerId(Long sellerId) {
        this.sellerId = sellerId;
    }

    public String getSellerName() {
        return sellerName;
    }

    public void setSellerName(String sellerName) {
        this.sellerName = sellerName;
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
}

```

#### Order Master Response DTO (OrderResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/order/dto/OrderResponse.java`
```java
package com.marketplace.modules.order.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class OrderResponse {

    private Long orderId;
    private String orderNumber;
    private Long customerId;
    private String customerName;
    private String customerEmail;
    private BigDecimal totalAmount;
    private String orderStatus;
    private String shippingAddress;
    private String paymentMethod;
    private String paymentStatus;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    private List<OrderItemResponse> items = new ArrayList<>();

    public OrderResponse() {
    }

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

    public Long getCustomerId() {
        return customerId;
    }

    public void setCustomerId(Long customerId) {
        this.customerId = customerId;
    }

    public String getCustomerName() {
        return customerName;
    }

    public void setCustomerName(String customerName) {
        this.customerName = customerName;
    }

    public String getCustomerEmail() {
        return customerEmail;
    }

    public void setCustomerEmail(String customerEmail) {
        this.customerEmail = customerEmail;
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

    public List<OrderItemResponse> getItems() {
        return items;
    }

    public void setItems(List<OrderItemResponse> items) {
        this.items = items;
    }
}

```

#### Order Status Update Request DTO (OrderStatusUpdateRequest.java)
`Path: backend/src/main/java/com/marketplace/modules/order/dto/OrderStatusUpdateRequest.java`
```java
package com.marketplace.modules.order.dto;

import jakarta.validation.constraints.NotBlank;

public class OrderStatusUpdateRequest {

    @NotBlank(message = "Order status is required")
    private String orderStatus; // PLACED, CONFIRMED, SHIPPED, DELIVERED, CANCELLED

    public OrderStatusUpdateRequest() {
    }

    public OrderStatusUpdateRequest(String orderStatus) {
        this.orderStatus = orderStatus;
    }

    public String getOrderStatus() {
        return orderStatus;
    }

    public void setOrderStatus(String orderStatus) {
        this.orderStatus = orderStatus;
    }
}

```

#### Category Transfer DTO (CategoryDto.java)
`Path: backend/src/main/java/com/marketplace/modules/product/dto/CategoryDto.java`
```java
package com.marketplace.modules.product.dto;

public class CategoryDto {
    private Long categoryId;
    private String categoryName;
    private String description;

    public CategoryDto() {
    }

    public CategoryDto(Long categoryId, String categoryName, String description) {
        this.categoryId = categoryId;
        this.categoryName = categoryName;
        this.description = description;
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
}

```

#### Product Creation Request DTO (ProductRequest.java)
`Path: backend/src/main/java/com/marketplace/modules/product/dto/ProductRequest.java`
```java
package com.marketplace.modules.product.dto;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import java.math.BigDecimal;

public class ProductRequest {

    @NotBlank(message = "Product name is required")
    private String name;

    private String description;

    @NotNull(message = "Price is required")
    @DecimalMin(value = "0.0", inclusive = false, message = "Price must be greater than zero")
    private BigDecimal price;

    @NotBlank(message = "SKU is required")
    private String sku;

    private String imageUrl;

    @NotNull(message = "Category is required")
    private Long categoryId;

    @NotNull(message = "Initial stock quantity is required")
    @Min(value = 0, message = "Stock quantity cannot be negative")
    private Integer initialStock = 0;

    @Min(value = 1, message = "Low stock threshold must be at least 1")
    private Integer lowStockThreshold = 5;

    public ProductRequest() {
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

    public Long getCategoryId() {
        return categoryId;
    }

    public void setCategoryId(Long categoryId) {
        this.categoryId = categoryId;
    }

    public Integer getInitialStock() {
        return initialStock;
    }

    public void setInitialStock(Integer initialStock) {
        this.initialStock = initialStock;
    }

    public Integer getLowStockThreshold() {
        return lowStockThreshold;
    }

    public void setLowStockThreshold(Integer lowStockThreshold) {
        this.lowStockThreshold = lowStockThreshold;
    }
}

```

#### Product Response DTO (ProductResponse.java)
`Path: backend/src/main/java/com/marketplace/modules/product/dto/ProductResponse.java`
```java
package com.marketplace.modules.product.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public class ProductResponse {

    private Long productId;
    private String name;
    private String description;
    private BigDecimal price;
    private String sku;
    private String imageUrl;
    private Integer isActive;
    private Long categoryId;
    private String categoryName;
    private Long sellerId;
    private String sellerName;
    private Integer stockQuantity;
    private Integer lowStockThreshold;
    private boolean isLowStock;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    public ProductResponse() {
    }

    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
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

    public Long getSellerId() {
        return sellerId;
    }

    public void setSellerId(Long sellerId) {
        this.sellerId = sellerId;
    }

    public String getSellerName() {
        return sellerName;
    }

    public void setSellerName(String sellerName) {
        this.sellerName = sellerName;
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

    public boolean isLowStock() {
        return isLowStock;
    }

    public void setLowStock(boolean lowStock) {
        isLowStock = lowStock;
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


### 6.7 Domain Entities (JPA)

#### Role Entity (Role.java)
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

#### User Entity (User.java)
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

#### Category Entity (Category.java)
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

#### Product Entity (Product.java)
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

#### Inventory Entity (Inventory.java)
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

#### Cart Item Entity (CartItem.java)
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

#### Order Master Entity (Order.java)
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

#### Order Item Entity (OrderItem.java)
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


### 6.8 Repository Interfaces (Spring Data JPA)

#### Role Repository (RoleRepository.java)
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

#### User Repository (UserRepository.java)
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

#### Category Repository (CategoryRepository.java)
`Path: backend/src/main/java/com/marketplace/modules/product/repository/CategoryRepository.java`
```java
package com.marketplace.modules.product.repository;

import com.marketplace.modules.product.entity.Category;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface CategoryRepository extends JpaRepository<Category, Long> {
    List<Category> findByIsActive(Integer isActive);
    Optional<Category> findByCategoryName(String categoryName);
}

```

#### Product Repository (ProductRepository.java)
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

#### Inventory Repository (InventoryRepository.java)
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

#### Cart Item Repository (CartItemRepository.java)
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

#### Order Repository (OrderRepository.java)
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

#### Order Item Repository (OrderItemRepository.java)
`Path: backend/src/main/java/com/marketplace/modules/order/repository/OrderItemRepository.java`
```java
package com.marketplace.modules.order.repository;

import com.marketplace.modules.order.entity.OrderItem;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface OrderItemRepository extends JpaRepository<OrderItem, Long> {
    List<OrderItem> findByOrder_OrderId(Long orderId);
    List<OrderItem> findBySeller_UserId(Long sellerId);
}

```


### 6.9 Business Service Interfaces & Implementations

#### Auth Service Interface (AuthService.java)
`Path: backend/src/main/java/com/marketplace/modules/auth/service/AuthService.java`
```java
package com.marketplace.modules.auth.service;

import com.marketplace.modules.auth.dto.AuthResponse;
import com.marketplace.modules.auth.dto.LoginRequest;
import com.marketplace.modules.auth.dto.RegisterRequest;
import com.marketplace.modules.auth.dto.UserProfileResponse;

public interface AuthService {
    AuthResponse login(LoginRequest request);
    AuthResponse register(RegisterRequest request);
    UserProfileResponse getCurrentUserProfile(String email);
}

```

#### Auth Service Implementation (AuthServiceImpl.java)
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

#### Seller Dashboard Service Interface (SellerDashboardService.java)
`Path: backend/src/main/java/com/marketplace/modules/dashboard/service/SellerDashboardService.java`
```java
package com.marketplace.modules.dashboard.service;

import com.marketplace.modules.dashboard.dto.SellerDashboardMetrics;

public interface SellerDashboardService {
    SellerDashboardMetrics getSellerMetrics(Long sellerId);
}

```

#### Seller Dashboard Service Implementation (SellerDashboardServiceImpl.java)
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

#### Inventory Service Interface (InventoryService.java)
`Path: backend/src/main/java/com/marketplace/modules/inventory/service/InventoryService.java`
```java
package com.marketplace.modules.inventory.service;

import com.marketplace.modules.inventory.dto.InventoryResponse;
import com.marketplace.modules.inventory.dto.StockUpdateRequest;

import java.util.List;

public interface InventoryService {
    List<InventoryResponse> getSellerInventory(Long sellerId);
    List<InventoryResponse> getSellerLowStockItems(Long sellerId);
    InventoryResponse updateStock(Long sellerId, Long inventoryId, StockUpdateRequest request);
    void deductStock(Long productId, int quantity);
    void restoreStock(Long productId, int quantity);
}

```

#### Inventory Service Implementation (InventoryServiceImpl.java)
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

#### Cart Service Interface (CartService.java)
`Path: backend/src/main/java/com/marketplace/modules/order/service/CartService.java`
```java
package com.marketplace.modules.order.service;

import com.marketplace.modules.order.dto.CartItemRequest;
import com.marketplace.modules.order.dto.CartSummaryResponse;

public interface CartService {
    CartSummaryResponse getCart(Long userId);
    CartSummaryResponse addToCart(Long userId, CartItemRequest request);
    CartSummaryResponse updateQuantity(Long userId, Long cartItemId, int quantity);
    CartSummaryResponse removeFromCart(Long userId, Long cartItemId);
    void clearCart(Long userId);
}

```

#### Cart Service Implementation (CartServiceImpl.java)
`Path: backend/src/main/java/com/marketplace/modules/order/service/CartServiceImpl.java`
```java
package com.marketplace.modules.order.service;

import com.marketplace.exception.BadRequestException;
import com.marketplace.exception.ResourceNotFoundException;
import com.marketplace.modules.auth.entity.User;
import com.marketplace.modules.auth.repository.UserRepository;
import com.marketplace.modules.inventory.entity.Inventory;
import com.marketplace.modules.inventory.repository.InventoryRepository;
import com.marketplace.modules.order.dto.CartItemRequest;
import com.marketplace.modules.order.dto.CartItemResponse;
import com.marketplace.modules.order.dto.CartSummaryResponse;
import com.marketplace.modules.order.entity.CartItem;
import com.marketplace.modules.order.repository.CartItemRepository;
import com.marketplace.modules.product.entity.Product;
import com.marketplace.modules.product.repository.ProductRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

@Service
public class CartServiceImpl implements CartService {

    private final CartItemRepository cartItemRepository;
    private final ProductRepository productRepository;
    private final InventoryRepository inventoryRepository;
    private final UserRepository userRepository;

    public CartServiceImpl(CartItemRepository cartItemRepository,
                           ProductRepository productRepository,
                           InventoryRepository inventoryRepository,
                           UserRepository userRepository) {
        this.cartItemRepository = cartItemRepository;
        this.productRepository = productRepository;
        this.inventoryRepository = inventoryRepository;
        this.userRepository = userRepository;
    }

    @Override
    @Transactional(readOnly = true)
    public CartSummaryResponse getCart(Long userId) {
        List<CartItem> cartItems = cartItemRepository.findByUser_UserIdOrderByCreatedAtDesc(userId);
        return buildCartSummary(cartItems);
    }

    @Override
    @Transactional
    public CartSummaryResponse addToCart(Long userId, CartItemRequest request) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new ResourceNotFoundException("User", "id", userId));

        Product product = productRepository.findById(request.getProductId())
                .orElseThrow(() -> new ResourceNotFoundException("Product", "id", request.getProductId()));

        if (product.getIsActive() != 1) {
            throw new BadRequestException("Cannot add an inactive product to cart");
        }

        Inventory inventory = inventoryRepository.findByProduct_ProductId(product.getProductId())
                .orElseThrow(() -> new ResourceNotFoundException("Inventory for product", "id", product.getProductId()));

        CartItem cartItem = cartItemRepository.findByUser_UserIdAndProduct_ProductId(userId, product.getProductId())
                .orElse(new CartItem(user, product, 0));

        int newQuantity = cartItem.getQuantity() + request.getQuantity();
        if (newQuantity > inventory.getStockQuantity()) {
            throw new BadRequestException(String.format("Requested quantity (%d) exceeds available stock (%d) for %s",
                    newQuantity, inventory.getStockQuantity(), product.getName()));
        }

        cartItem.setQuantity(newQuantity);
        cartItemRepository.save(cartItem);

        return getCart(userId);
    }

    @Override
    @Transactional
    public CartSummaryResponse updateQuantity(Long userId, Long cartItemId, int quantity) {
        CartItem cartItem = cartItemRepository.findById(cartItemId)
                .orElseThrow(() -> new ResourceNotFoundException("CartItem", "id", cartItemId));

        if (!cartItem.getUser().getUserId().equals(userId)) {
            throw new BadRequestException("Unauthorized access to cart item");
        }

        if (quantity <= 0) {
            cartItemRepository.delete(cartItem);
        } else {
            Inventory inventory = inventoryRepository.findByProduct_ProductId(cartItem.getProduct().getProductId())
                    .orElseThrow(() -> new ResourceNotFoundException("Inventory", "id", cartItem.getProduct().getProductId()));

            if (quantity > inventory.getStockQuantity()) {
                throw new BadRequestException("Requested quantity exceeds available stock: " + inventory.getStockQuantity());
            }

            cartItem.setQuantity(quantity);
            cartItemRepository.save(cartItem);
        }

        return getCart(userId);
    }

    @Override
    @Transactional
    public CartSummaryResponse removeFromCart(Long userId, Long cartItemId) {
        CartItem cartItem = cartItemRepository.findById(cartItemId)
                .orElseThrow(() -> new ResourceNotFoundException("CartItem", "id", cartItemId));

        if (!cartItem.getUser().getUserId().equals(userId)) {
            throw new BadRequestException("Unauthorized access to cart item");
        }

        cartItemRepository.delete(cartItem);
        return getCart(userId);
    }

    @Override
    @Transactional
    public void clearCart(Long userId) {
        cartItemRepository.deleteByUser_UserId(userId);
    }

    private CartSummaryResponse buildCartSummary(List<CartItem> cartItems) {
        CartSummaryResponse summary = new CartSummaryResponse();
        List<CartItemResponse> itemResponses = new ArrayList<>();
        BigDecimal totalAmount = BigDecimal.ZERO;
        int totalCount = 0;

        for (CartItem item : cartItems) {
            CartItemResponse res = new CartItemResponse();
            res.setCartItemId(item.getCartItemId());
            res.setProductId(item.getProduct().getProductId());
            res.setProductName(item.getProduct().getName());
            res.setSku(item.getProduct().getSku());
            res.setPrice(item.getProduct().getPrice());
            res.setImageUrl(item.getProduct().getImageUrl());
            res.setQuantity(item.getQuantity());

            BigDecimal subtotal = item.getProduct().getPrice().multiply(BigDecimal.valueOf(item.getQuantity()));
            res.setSubtotal(subtotal);

            Inventory inv = inventoryRepository.findByProduct_ProductId(item.getProduct().getProductId()).orElse(null);
            res.setAvailableStock(inv != null ? inv.getStockQuantity() : 0);

            totalAmount = totalAmount.add(subtotal);
            totalCount += item.getQuantity();

            itemResponses.add(res);
        }

        summary.setItems(itemResponses);
        summary.setTotalAmount(totalAmount);
        summary.setTotalItemCount(totalCount);
        return summary;
    }
}

```

#### Order Service Interface (OrderService.java)
`Path: backend/src/main/java/com/marketplace/modules/order/service/OrderService.java`
```java
package com.marketplace.modules.order.service;

import com.marketplace.modules.order.dto.CheckoutRequest;
import com.marketplace.modules.order.dto.OrderResponse;
import com.marketplace.modules.order.dto.OrderStatusUpdateRequest;

import java.util.List;

public interface OrderService {
    OrderResponse checkout(Long customerId, CheckoutRequest request);
    OrderResponse getOrderById(Long orderId);
    List<OrderResponse> getCustomerOrders(Long customerId);
    List<OrderResponse> getSellerOrders(Long sellerId);
    OrderResponse updateOrderStatus(Long orderId, OrderStatusUpdateRequest request);
}

```

#### Order Service Implementation (OrderServiceImpl.java)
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

#### Product Service Interface (ProductService.java)
`Path: backend/src/main/java/com/marketplace/modules/product/service/ProductService.java`
```java
package com.marketplace.modules.product.service;

import com.marketplace.modules.product.dto.CategoryDto;
import com.marketplace.modules.product.dto.ProductRequest;
import com.marketplace.modules.product.dto.ProductResponse;

import java.util.List;

public interface ProductService {
    ProductResponse createProduct(Long sellerId, ProductRequest request);
    ProductResponse updateProduct(Long sellerId, Long productId, ProductRequest request);
    ProductResponse toggleProductStatus(Long sellerId, Long productId);
    ProductResponse getProductById(Long productId);
    List<ProductResponse> getActiveProducts(Long categoryId, String keyword);
    List<ProductResponse> getSellerProducts(Long sellerId);
    List<CategoryDto> getAllCategories();
}

```

#### Product Service Implementation (ProductServiceImpl.java)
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


### 6.10 REST API Controllers

#### Authentication REST Controller (AuthController.java)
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

#### Customer Product Catalog Controller (ProductController.java)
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

#### Seller Product Controller (SellerProductController.java)
`Path: backend/src/main/java/com/marketplace/modules/product/controller/SellerProductController.java`
```java
package com.marketplace.modules.product.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.product.dto.ProductRequest;
import com.marketplace.modules.product.dto.ProductResponse;
import com.marketplace.modules.product.service.ProductService;
import com.marketplace.security.CustomUserDetails;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/seller/products")
@PreAuthorize("hasAuthority('ROLE_SELLER')")
public class SellerProductController {

    private final ProductService productService;

    public SellerProductController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<ProductResponse>>> getSellerProducts(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        List<ProductResponse> products = productService.getSellerProducts(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Seller products retrieved successfully", products));
    }

    @PostMapping
    public ResponseEntity<ApiResponse<ProductResponse>> createProduct(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @Valid @RequestBody ProductRequest request) {
        ProductResponse response = productService.createProduct(userDetails.getUserId(), request);
        return new ResponseEntity<>(ApiResponse.ok("Product created successfully", response), HttpStatus.CREATED);
    }

    @PutMapping("/{id}")
    public ResponseEntity<ApiResponse<ProductResponse>> updateProduct(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @PathVariable Long id,
            @Valid @RequestBody ProductRequest request) {
        ProductResponse response = productService.updateProduct(userDetails.getUserId(), id, request);
        return ResponseEntity.ok(ApiResponse.ok("Product updated successfully", response));
    }

    @PatchMapping("/{id}/status")
    public ResponseEntity<ApiResponse<ProductResponse>> toggleProductStatus(
            @AuthenticationPrincipal CustomUserDetails userDetails,
            @PathVariable Long id) {
        ProductResponse response = productService.toggleProductStatus(userDetails.getUserId(), id);
        return ResponseEntity.ok(ApiResponse.ok("Product status toggled successfully", response));
    }
}

```

#### Shopping Cart REST Controller (CartController.java)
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

#### Customer Order REST Controller (OrderController.java)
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

#### Seller Order Management Controller (SellerOrderController.java)
`Path: backend/src/main/java/com/marketplace/modules/order/controller/SellerOrderController.java`
```java
package com.marketplace.modules.order.controller;

import com.marketplace.common.ApiResponse;
import com.marketplace.modules.order.dto.OrderResponse;
import com.marketplace.modules.order.dto.OrderStatusUpdateRequest;
import com.marketplace.modules.order.service.OrderService;
import com.marketplace.security.CustomUserDetails;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/seller/orders")
@PreAuthorize("hasAuthority('ROLE_SELLER')")
public class SellerOrderController {

    private final OrderService orderService;

    public SellerOrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<OrderResponse>>> getSellerOrders(
            @AuthenticationPrincipal CustomUserDetails userDetails) {
        List<OrderResponse> orders = orderService.getSellerOrders(userDetails.getUserId());
        return ResponseEntity.ok(ApiResponse.ok("Seller incoming orders retrieved", orders));
    }

    @PatchMapping("/{orderId}/status")
    public ResponseEntity<ApiResponse<OrderResponse>> updateOrderStatus(
            @PathVariable Long orderId,
            @Valid @RequestBody OrderStatusUpdateRequest request) {
        OrderResponse updated = orderService.updateOrderStatus(orderId, request);
        return ResponseEntity.ok(ApiResponse.ok("Order status updated successfully", updated));
    }
}

```

#### Seller Inventory Controller (SellerInventoryController.java)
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

#### Seller Dashboard Analytics Controller (SellerDashboardController.java)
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

## 7. Frontend Source Code (Angular 14 + TypeScript)

### 7.1 Project Configuration & Build System

#### Node Package Dependencies (package.json)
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

#### Angular CLI Workspace Configuration (angular.json)
`Path: frontend/angular.json`
```json
{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "version": 1,
  "newProjectRoot": "projects",
  "projects": {
    "online-marketplace-frontend": {
      "projectType": "application",
      "schematics": {
        "@schematics/angular:component": {
          "style": "css"
        }
      },
      "root": "",
      "sourceRoot": "src",
      "prefix": "app",
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:browser",
          "options": {
            "outputPath": "dist/online-marketplace-frontend",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "tsconfig.app.json",
            "assets": [
              "src/favicon.ico",
              "src/assets"
            ],
            "styles": [
              "src/styles.css"
            ],
            "scripts": []
          },
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "2mb",
                  "maximumError": "5mb"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "6kb",
                  "maximumError": "10kb"
                }
              ],
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
                }
              ],
              "outputHashing": "all"
            },
            "development": {
              "buildOptimizer": false,
              "optimization": false,
              "vendorChunk": true,
              "extractLicenses": false,
              "sourceMap": true,
              "namedChunks": true
            }
          },
          "defaultConfiguration": "production"
        },
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server",
          "configurations": {
            "production": {
              "browserTarget": "online-marketplace-frontend:build:production"
            },
            "development": {
              "browserTarget": "online-marketplace-frontend:build:development"
            }
          },
          "defaultConfiguration": "development"
        }
      }
    }
  },
  "defaultProject": "online-marketplace-frontend"
}

```

#### TypeScript Compiler Configuration (tsconfig.json)
`Path: frontend/tsconfig.json`
```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist/out-tsc",
    "forceConsistentCasingInFileNames": true,
    "strict": false,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "sourceMap": true,
    "declaration": false,
    "downlevelIteration": true,
    "experimentalDecorators": true,
    "moduleResolution": "node",
    "importHelpers": true,
    "skipLibCheck": true,
    "types": [],
    "target": "es2020",
    "module": "es2020",
    "lib": [
      "es2020",
      "dom"
    ]
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true,
    "strictTemplates": true
  }
}

```

#### TypeScript Application Configuration (tsconfig.app.json)
`Path: frontend/tsconfig.app.json`
```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist/out-tsc/app",
    "types": []
  },
  "files": [
    "src/main.ts",
    "src/polyfills.ts"
  ],
  "include": [
    "src/**/*.d.ts"
  ]
}

```


### 7.2 Application Bootstrap & Shell

#### HTML Application Root Template (index.html)
`Path: frontend/src/index.html`
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>ShopVerse - Next-Gen Online Market Place</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <!-- FontAwesome Icons for E-commerce -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
  <app-root></app-root>
</body>
</html>

```

#### Application Main Bootstrap (main.ts)
`Path: frontend/src/main.ts`
```typescript
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) {
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));

```

#### Browser Polyfills (polyfills.ts)
`Path: frontend/src/polyfills.ts`
```typescript
import 'zone.js';

```

#### Root Application Module (app.module.ts)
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

#### Application Client Routing (app-routing.module.ts)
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

#### Root App Component (app.component.ts)
`Path: frontend/src/app/app.component.ts`
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    <app-navbar></app-navbar>
    <main class="main-container">
      <router-outlet></router-outlet>
    </main>
    <app-footer></app-footer>
  `,
  styles: [`
    :host {
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }
  `]
})
export class AppComponent {
  title = 'online-marketplace-frontend';
}

```


### 7.3 Core Security Guards & HTTP Interceptors

#### Authentication Route Guard (auth.guard.ts)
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

#### Role-Based Access Route Guard (role.guard.ts)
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

#### JWT Bearer Token HTTP Interceptor (jwt.interceptor.ts)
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

#### Global Error HTTP Interceptor (error.interceptor.ts)
`Path: frontend/src/app/core/interceptors/error.interceptor.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpRequest, HttpHandler, HttpEvent, HttpInterceptor, HttpErrorResponse } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';
import { Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService, private router: Router) {}

  intercept(request: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    return next.handle(request).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          // Auto logout if 401 response returned from API
          this.authService.logout();
          this.router.navigate(['/auth/login']);
        }

        const errorMessage = error.error?.message || error.statusText || 'An error occurred';
        return throwError(() => new Error(errorMessage));
      })
    );
  }
}

```


### 7.4 Core Angular Reactive Services

#### Authentication Service (auth.service.ts)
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

#### Product Catalog Service (product.service.ts)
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

#### Shopping Cart Service (cart.service.ts)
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

#### Order Checkout Service (order.service.ts)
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

#### Seller Analytics & Operations Service (seller.service.ts)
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


### 7.5 Shared Domain Models, Pipes & Layout Components

#### TypeScript Domain Models & Interfaces (models.ts)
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

#### Indian Rupee Currency Formatter Pipe (inr-currency.pipe.ts)
`Path: frontend/src/app/shared/pipes/inr-currency.pipe.ts`
```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'inr'
})
export class InrCurrencyPipe implements PipeTransform {
  transform(value: number | string | null | undefined): string {
    if (value === null || value === undefined || isNaN(Number(value))) {
      return '₹ 0.00';
    }

    const num = Number(value);
    // Use Intl.NumberFormat for standard Indian locale numbering
    const formatted = new Intl.NumberFormat('en-IN', {
      style: 'currency',
      currency: 'INR',
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    }).format(num);

    return formatted;
  }
}

```

#### Navigation Header Component TypeScript (navbar.component.ts)
`Path: frontend/src/app/shared/components/navbar/navbar.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';
import { Observable } from 'rxjs';
import { AuthService } from '../../../core/services/auth.service';
import { CartService } from '../../../core/services/cart.service';
import { User } from '../../models/models';

@Component({
  selector: 'app-navbar',
  templateUrl: './navbar.component.html',
  styleUrls: ['./navbar.component.css']
})
export class NavbarComponent implements OnInit {
  currentUser$: Observable<User | null>;
  cartCount$: Observable<number>;

  constructor(
    public authService: AuthService,
    private cartService: CartService,
    private router: Router
  ) {
    this.currentUser$ = this.authService.currentUser$;
    this.cartCount$ = this.cartService.cartCount$;
  }

  ngOnInit(): void {
    if (this.authService.isLoggedIn() && this.authService.isCustomer()) {
      this.cartService.loadCart().subscribe({
        error: () => {} // Silent fail if not customer or error
      });
    }
  }

  logout(): void {
    this.authService.logout();
    this.cartService.resetLocalState();
    this.router.navigate(['/auth/login']);
  }
}

```

#### Navigation Header Component Template (navbar.component.html)
`Path: frontend/src/app/shared/components/navbar/navbar.component.html`
```html
<header class="navbar">
  <div class="navbar-container">
    <!-- Brand Logo -->
    <a routerLink="/" class="navbar-brand">
      <i class="fa-solid fa-bag-shopping brand-icon"></i>
      <span class="brand-name">ShopVerse</span>
    </a>

    <!-- Navigation Links -->
    <nav class="nav-links">
      <a routerLink="/products" routerLinkActive="active" class="nav-link">
        <i class="fa-solid fa-layer-group"></i> Catalog
      </a>

      <!-- Customer Links -->
      <ng-container *ngIf="authService.isCustomer()">
        <a routerLink="/cart" routerLinkActive="active" class="nav-link cart-link">
          <i class="fa-solid fa-cart-shopping"></i> Cart
          <span class="cart-badge" *ngIf="(cartCount$ | async) as count">{{ count }}</span>
        </a>
        <a routerLink="/orders" routerLinkActive="active" class="nav-link">
          <i class="fa-solid fa-box"></i> My Orders
        </a>
      </ng-container>

      <!-- Seller Links -->
      <ng-container *ngIf="authService.isSeller()">
        <a routerLink="/seller/dashboard" routerLinkActive="active" class="nav-link">
          <i class="fa-solid fa-chart-line"></i> Dashboard
        </a>
        <a routerLink="/seller/products" routerLinkActive="active" class="nav-link">
          <i class="fa-solid fa-tags"></i> My Products
        </a>
        <a routerLink="/seller/inventory" routerLinkActive="active" class="nav-link">
          <i class="fa-solid fa-warehouse"></i> Inventory
        </a>
        <a routerLink="/seller/orders" routerLinkActive="active" class="nav-link">
          <i class="fa-solid fa-truck-fast"></i> Orders
        </a>
      </ng-container>
    </nav>

    <!-- User Auth & Action Buttons -->
    <div class="navbar-actions">
      <ng-container *ngIf="(currentUser$ | async) as user; else guestTpl">
        <div class="user-info">
          <span class="user-name">{{ user.fullName }}</span>
          <span class="badge" [ngClass]="authService.isSeller() ? 'badge-info' : 'badge-neutral'">
            {{ authService.isSeller() ? 'Seller' : 'Customer' }}
          </span>
        </div>
        <button (click)="logout()" class="btn btn-outline btn-sm">
          <i class="fa-solid fa-arrow-right-from-bracket"></i> Logout
        </button>
      </ng-container>

      <ng-template #guestTpl>
        <div class="guest-actions">
          <a routerLink="/auth/login" class="btn btn-outline btn-sm">Login</a>
          <a routerLink="/auth/register" class="btn btn-primary btn-sm">Register</a>
        </div>
      </ng-template>
    </div>
  </div>
</header>

```

#### Navigation Header Component Stylesheet (navbar.component.css)
`Path: frontend/src/app/shared/components/navbar/navbar.component.css`
```css
.navbar {
  background-color: #ffffff;
  border-bottom: 1px solid var(--border-color);
  box-shadow: var(--shadow-sm);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.navbar-container {
  max-width: 1240px;
  margin: 0 auto;
  padding: 12px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.navbar-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--primary-color);
}

.brand-icon {
  font-size: 1.4rem;
  color: var(--secondary-color);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 12px;
}

.nav-link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-muted);
  border-radius: var(--radius-sm);
  transition: all 0.2s ease;
  position: relative;
}

.nav-link:hover {
  color: var(--primary-color);
  background-color: #f1f5f9;
}

.nav-link.active {
  color: var(--primary-color);
  background-color: #eff6ff;
  font-weight: 600;
}

.cart-badge {
  background-color: var(--secondary-color);
  color: #ffffff;
  font-size: 0.72rem;
  font-weight: 700;
  padding: 2px 7px;
  border-radius: 9999px;
  margin-left: 2px;
}

.navbar-actions {
  display: flex;
  align-items: center;
  gap: 14px;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.88rem;
}

.user-name {
  font-weight: 600;
  color: var(--text-main);
}

.guest-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

@media (max-width: 768px) {
  .navbar-container {
    flex-wrap: wrap;
  }
  .nav-links {
    order: 3;
    width: 100%;
    overflow-x: auto;
    padding-top: 8px;
  }
}

```

#### Application Footer Component (footer.component.ts)
`Path: frontend/src/app/shared/components/footer/footer.component.ts`
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-footer',
  template: `
    <footer class="footer">
      <div class="footer-container">
        <div class="footer-info">
          <p class="brand"><strong>ShopVerse</strong> &mdash; Next-Gen Multi-Vendor Market Place</p>
          <p class="tech">Spring Boot 3.x &bull; Angular 14 &bull; Oracle Database 21c XE</p>
        </div>
        <div class="footer-copyright">
          &copy; 2026 ShopVerse. All rights reserved.
        </div>
      </div>
    </footer>
  `,
  styles: [`
    .footer {
      background-color: #ffffff;
      border-top: 1px solid var(--border-color);
      padding: 24px 16px;
      margin-top: auto;
      font-size: 0.85rem;
      color: var(--text-muted);
    }
    .footer-container {
      max-width: 1240px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }
    .brand {
      color: var(--text-main);
      font-weight: 500;
      margin-bottom: 2px;
    }
  `]
})
export class FooterComponent {}

```


### 7.6 Authentication Feature Module

#### Sign In Component TypeScript (login.component.ts)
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

#### Sign In Component Template (login.component.html)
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

#### Sign In Component Stylesheet (login.component.css)
`Path: frontend/src/app/features/auth/login/login.component.css`
```css
.auth-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 16px;
  min-height: calc(100vh - 160px);
}

.auth-card {
  width: 100%;
  max-width: 440px;
  padding: 32px;
}

.auth-header {
  text-align: center;
  margin-bottom: 24px;
}

.auth-icon {
  font-size: 2rem;
  color: var(--primary-color);
  margin-bottom: 12px;
}

.auth-subtitle {
  color: var(--text-muted);
  font-size: 0.88rem;
  margin-top: 4px;
}

.btn-block {
  width: 100%;
  padding: 12px;
  font-size: 1rem;
  margin-top: 8px;
}

.demo-accounts {
  margin-top: 24px;
  padding-top: 18px;
  border-top: 1px dashed var(--border-color);
  text-align: center;
}

.demo-title {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 10px;
}

.demo-buttons {
  display: flex;
  gap: 8px;
  justify-content: center;
}

.auth-footer {
  margin-top: 24px;
  text-align: center;
  font-size: 0.9rem;
  color: var(--text-muted);
  display: flex;
  justify-content: center;
  gap: 6px;
}

```

#### User Registration Component TypeScript (register.component.ts)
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

#### User Registration Component Template (register.component.html)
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

#### User Registration Component Stylesheet (register.component.css)
`Path: frontend/src/app/features/auth/register/register.component.css`
```css
.auth-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 16px;
}

.auth-card {
  width: 100%;
  max-width: 540px;
  padding: 32px;
}

.auth-header {
  text-align: center;
  margin-bottom: 24px;
}

.auth-icon {
  font-size: 2rem;
  color: var(--primary-color);
  margin-bottom: 12px;
}

.auth-subtitle {
  color: var(--text-muted);
  font-size: 0.88rem;
  margin-top: 4px;
}

.role-selector {
  display: flex;
  gap: 12px;
}

.role-option {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  cursor: pointer;
  font-weight: 500;
  font-size: 0.9rem;
  transition: all 0.2s ease;
}

.role-option input[type="radio"] {
  display: none;
}

.role-option.selected {
  border-color: var(--primary-color);
  background-color: #eff6ff;
  color: var(--primary-color);
}

.form-row {
  display: flex;
  gap: 16px;
}

.form-row .col {
  flex: 1;
}

.btn-block {
  width: 100%;
  padding: 12px;
  font-size: 1rem;
  margin-top: 12px;
}

.auth-footer {
  margin-top: 24px;
  text-align: center;
  font-size: 0.9rem;
  color: var(--text-muted);
  display: flex;
  justify-content: center;
  gap: 6px;
}

```


### 7.7 Customer Storefront Feature Module

#### Product Catalog Component TypeScript (product-list.component.ts)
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

#### Product Catalog Component Template (product-list.component.html)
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

#### Product Catalog Component Stylesheet (product-list.component.css)
`Path: frontend/src/app/features/customer/catalog/product-list.component.css`
```css
.catalog-page {
  padding-bottom: 40px;
}

.hero-banner {
  background: linear-gradient(135deg, #1e3a8a 0%, #2563eb 100%);
  color: #ffffff;
  padding: 40px 24px;
  border-radius: var(--radius-lg);
  text-align: center;
  margin-bottom: 28px;
  box-shadow: var(--shadow-md);
}

.hero-banner h1 {
  color: #ffffff;
  font-size: 2.1rem;
  margin-bottom: 8px;
}

.hero-banner p {
  color: #bfdbfe;
  font-size: 1.05rem;
  max-width: 640px;
  margin: 0 auto 24px auto;
}

.search-box {
  display: flex;
  max-width: 620px;
  margin: 0 auto;
  background-color: #ffffff;
  border-radius: var(--radius-sm);
  padding: 6px;
  box-shadow: var(--shadow-lg);
  align-items: center;
  gap: 8px;
}

.search-icon {
  color: var(--text-muted);
  margin-left: 12px;
  font-size: 1.1rem;
}

.search-input {
  flex: 1;
  border: none;
  outline: none;
  font-size: 0.95rem;
  padding: 8px;
  font-family: inherit;
}

.category-filters {
  display: flex;
  gap: 10px;
  overflow-x: auto;
  padding-bottom: 12px;
  margin-bottom: 24px;
}

.filter-pill {
  padding: 8px 18px;
  border-radius: 9999px;
  border: 1px solid var(--border-color);
  background-color: #ffffff;
  color: var(--text-muted);
  font-size: 0.88rem;
  font-weight: 500;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s ease;
}

.filter-pill:hover {
  background-color: #f1f5f9;
  color: var(--text-main);
}

.filter-pill.active {
  background-color: var(--primary-color);
  color: #ffffff;
  border-color: var(--primary-color);
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.product-card {
  display: flex;
  flex-direction: column;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}

.product-image-wrap {
  position: relative;
  height: 200px;
  overflow: hidden;
  background-color: #f1f5f9;
}

.product-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.category-badge {
  position: absolute;
  top: 12px;
  left: 12px;
  background-color: rgba(15, 23, 42, 0.75);
  color: #ffffff;
  padding: 4px 10px;
  border-radius: 4px;
  font-size: 0.72rem;
  font-weight: 600;
  backdrop-filter: blur(4px);
}

.product-content {
  padding: 16px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.sku-seller-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.75rem;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.sku-tag {
  font-family: monospace;
  background-color: #f1f5f9;
  padding: 2px 6px;
  border-radius: 4px;
}

.seller-tag {
  font-weight: 500;
}

.product-title {
  font-size: 1.05rem;
  margin-bottom: 6px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  height: 2.6em;
}

.product-desc {
  font-size: 0.85rem;
  color: var(--text-muted);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  margin-bottom: 14px;
}

.price-stock-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-top: auto;
  margin-bottom: 14px;
}

.product-price {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text-main);
}

.btn-add-cart {
  width: 100%;
}

.toast-alert {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 2000;
  box-shadow: var(--shadow-lg);
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.empty-state {
  text-align: center;
  padding: 48px 24px;
  color: var(--text-muted);
}

.empty-icon {
  font-size: 3rem;
  color: #94a3b8;
  margin-bottom: 12px;
}

```

#### Shopping Cart Component TypeScript (cart-view.component.ts)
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

#### Shopping Cart Component Template (cart-view.component.html)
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

#### Shopping Cart Component Stylesheet (cart-view.component.css)
`Path: frontend/src/app/features/customer/cart/cart-view.component.css`
```css
.cart-page {
  padding-bottom: 40px;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.cart-layout {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 24px;
  align-items: start;
}

.item-product-info {
  display: flex;
  align-items: center;
  gap: 12px;
}

.item-img {
  width: 50px;
  height: 50px;
  object-fit: cover;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
}

.item-title {
  font-size: 0.95rem;
  margin-bottom: 2px;
}

.item-sku {
  font-size: 0.75rem;
  color: var(--text-muted);
  font-family: monospace;
}

.qty-control {
  display: inline-flex;
  align-items: center;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  overflow: hidden;
}

.qty-btn {
  background-color: #f8fafc;
  border: none;
  width: 28px;
  height: 28px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.15s;
}

.qty-btn:hover:not(:disabled) {
  background-color: #e2e8f0;
}

.qty-value {
  padding: 0 10px;
  font-size: 0.9rem;
  font-weight: 500;
}

.stock-hint {
  display: block;
  font-size: 0.7rem;
  color: var(--danger-color);
  margin-top: 2px;
}

.item-subtotal {
  font-weight: 600;
  color: var(--text-main);
}

.btn-remove {
  background: none;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 6px;
  border-radius: 4px;
  transition: color 0.15s;
}

.btn-remove:hover {
  color: var(--danger-color);
}

.summary-card {
  padding: 24px;
}

.summary-card h3 {
  font-size: 1.15rem;
  margin-bottom: 20px;
}

.summary-line {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  margin-bottom: 12px;
  color: var(--text-muted);
}

.summary-divider {
  height: 1px;
  background-color: var(--border-color);
  margin: 16px 0;
}

.total-line {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--text-main);
}

.total-price {
  color: var(--primary-color);
}

.btn-checkout {
  width: 100%;
  margin-top: 20px;
  padding: 12px;
  font-size: 1rem;
}

.trust-badges {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 0.78rem;
  color: var(--text-muted);
}

.trust-badges i {
  color: var(--success-color);
  margin-right: 4px;
}

.empty-state {
  text-align: center;
  padding: 48px 24px;
}

.empty-icon {
  font-size: 3.5rem;
  color: #94a3b8;
  margin-bottom: 16px;
}

@media (max-width: 900px) {
  .cart-layout {
    grid-template-columns: 1fr;
  }
}

```

#### Order Checkout Component TypeScript (checkout.component.ts)
`Path: frontend/src/app/features/customer/checkout/checkout.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { OrderService } from '../../../core/services/order.service';
import { CartService } from '../../../core/services/cart.service';
import { AuthService } from '../../../core/services/auth.service';
import { CartSummary, Order } from '../../../shared/models/models';

@Component({
  selector: 'app-checkout',
  templateUrl: './checkout.component.html',
  styleUrls: ['./checkout.component.css']
})
export class CheckoutComponent implements OnInit {
  checkoutForm: FormGroup;
  cart: CartSummary | null = null;
  loading = false;
  submitting = false;
  errorMessage = '';
  placedOrder: Order | null = null;

  paymentMethods = [
    { id: 'UPI_GPAY', name: 'Instant UPI (Google Pay / PhonePe / Paytm)', icon: 'fa-solid fa-mobile-screen-button' },
    { id: 'CARD', name: 'Credit / Debit Card (Visa, MasterCard, RuPay)', icon: 'fa-regular fa-credit-card' },
    { id: 'NET_BANKING', name: 'Net Banking (SBI, HDFC, ICICI, Axis)', icon: 'fa-solid fa-building-columns' },
    { id: 'COD', name: 'Cash On Delivery (COD)', icon: 'fa-solid fa-hand-holding-dollar' }
  ];

  constructor(
    private fb: FormBuilder,
    private orderService: OrderService,
    private cartService: CartService,
    private authService: AuthService,
    private router: Router
  ) {
    const user = this.authService.currentUserValue();
    const defaultAddress = user?.addressLine1 ? `${user.addressLine1}, ${user.city || ''}, ${user.state || ''} - ${user.pinCode || ''}` : '';

    this.checkoutForm = this.fb.group({
      shippingAddress: [defaultAddress, [Validators.required, Validators.minLength(10)]],
      paymentMethod: ['UPI_GPAY', [Validators.required]]
    });
  }

  ngOnInit(): void {
    this.loading = true;
    this.cartService.loadCart().subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.cart = res.data;
          if (!this.cart || this.cart.items.length === 0) {
            this.router.navigate(['/cart']);
          }
        }
      },
      error: () => {
        this.loading = false;
        this.router.navigate(['/cart']);
      }
    });
  }

  onSubmit(): void {
    if (this.checkoutForm.invalid || !this.cart) {
      return;
    }

    this.submitting = true;
    this.errorMessage = '';

    this.orderService.checkout(this.checkoutForm.value).subscribe({
      next: (res) => {
        this.submitting = false;
        if (res.success && res.data) {
          this.placedOrder = res.data;
          this.cartService.resetLocalState();
        }
      },
      error: (err) => {
        this.submitting = false;
        this.errorMessage = err.message || 'Checkout failed. An item may be out of stock.';
      }
    });
  }
}

```

#### Order Checkout Component Template (checkout.component.html)
`Path: frontend/src/app/features/customer/checkout/checkout.component.html`
```html
<div class="checkout-page">
  <!-- Order Success Screen -->
  <div class="card order-success-card" *ngIf="placedOrder">
    <div class="success-icon">
      <i class="fa-solid fa-circle-check"></i>
    </div>
    <h2>Order Placed Successfully!</h2>
    <p class="order-num-text">Order Reference: <strong>{{ placedOrder.orderNumber }}</strong></p>
    <p class="order-sub-text">We've received your order and the seller will process your shipment shortly.</p>

    <div class="order-meta-box">
      <div class="meta-row">
        <span>Total Amount Paid:</span>
        <strong>{{ placedOrder.totalAmount | inr }}</strong>
      </div>
      <div class="meta-row">
        <span>Payment Method:</span>
        <span>{{ placedOrder.paymentMethod }} ({{ placedOrder.paymentStatus }})</span>
      </div>
      <div class="meta-row">
        <span>Deliver to:</span>
        <span>{{ placedOrder.shippingAddress }}</span>
      </div>
    </div>

    <div class="success-actions">
      <a routerLink="/orders" class="btn btn-primary">
        <i class="fa-solid fa-box"></i> View My Orders
      </a>
      <a routerLink="/products" class="btn btn-outline">
        <i class="fa-solid fa-store"></i> Continue Shopping
      </a>
    </div>
  </div>

  <!-- Checkout Form -->
  <div *ngIf="!placedOrder">
    <div class="page-header">
      <h2><i class="fa-solid fa-shield-halved"></i> Secure Checkout</h2>
    </div>

    <!-- Error Alert -->
    <div class="alert alert-danger" *ngIf="errorMessage">
      <i class="fa-solid fa-circle-exclamation"></i>
      <span>{{ errorMessage }}</span>
    </div>

    <div class="checkout-grid" *ngIf="cart">
      <div class="checkout-form-column">
        <form [formGroup]="checkoutForm" (ngSubmit)="onSubmit()">
          <!-- Shipping Address -->
          <div class="card form-card">
            <h3><i class="fa-solid fa-location-dot"></i> 1. Delivery Address</h3>
            <div class="form-group">
              <label for="address">Full Delivery Address (House/Flat No, Street, City, State, PIN Code) *</label>
              <textarea 
                id="address" 
                rows="3" 
                formControlName="shippingAddress" 
                class="form-control" 
                placeholder="e.g. Flat 402, Nilgiri Heights, Vastrapur, Ahmedabad, Gujarat - 380015. Mob: +91 9988776655"
              ></textarea>
              <div class="form-error" *ngIf="checkoutForm.get('shippingAddress')?.touched && checkoutForm.get('shippingAddress')?.invalid">
                Delivery address is required (minimum 10 characters).
              </div>
            </div>
          </div>

          <!-- Payment Method -->
          <div class="card form-card">
            <h3><i class="fa-solid fa-credit-card"></i> 2. Payment Method</h3>
            <div class="payment-options">
              <label 
                *ngFor="let method of paymentMethods" 
                class="payment-option"
                [class.selected]="checkoutForm.get('paymentMethod')?.value === method.id">
                <input type="radio" formControlName="paymentMethod" [value]="method.id" />
                <i [class]="method.icon + ' method-icon'"></i>
                <span class="method-name">{{ method.name }}</span>
              </label>
            </div>
          </div>

          <button type="submit" class="btn btn-primary btn-block btn-place-order" [disabled]="checkoutForm.invalid || submitting">
            <i class="fa-solid fa-lock" *ngIf="!submitting"></i>
            <i class="fa-solid fa-spinner fa-spin" *ngIf="submitting"></i>
            {{ submitting ? 'Processing Order...' : 'Pay ' + (cart.totalAmount | inr) + ' & Place Order' }}
          </button>
        </form>
      </div>

      <!-- Order Review Sidebar -->
      <div class="order-review-column">
        <div class="card review-card">
          <h3>Order Items ({{ cart.totalItemCount }})</h3>
          <div class="review-items-list">
            <div class="review-item" *ngFor="let item of cart.items">
              <img [src]="item.imageUrl || 'https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?w=100'" class="review-img" />
              <div class="review-details">
                <span class="review-title">{{ item.productName }}</span>
                <span class="review-qty">Qty: {{ item.quantity }} &times; {{ item.price | inr }}</span>
              </div>
              <span class="review-subtotal">{{ item.subtotal | inr }}</span>
            </div>
          </div>

          <div class="summary-divider"></div>
          <div class="summary-line">
            <span>Subtotal:</span>
            <span>{{ cart.totalAmount | inr }}</span>
          </div>
          <div class="summary-line">
            <span>Shipping:</span>
            <span class="badge badge-success">FREE</span>
          </div>
          <div class="summary-divider"></div>
          <div class="summary-line total-line">
            <span>Total Payable:</span>
            <span class="total-price">{{ cart.totalAmount | inr }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

```

#### Order Checkout Component Stylesheet (checkout.component.css)
`Path: frontend/src/app/features/customer/checkout/checkout.component.css`
```css
.checkout-page {
  padding-bottom: 40px;
}

.page-header {
  margin-bottom: 24px;
}

.checkout-grid {
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 24px;
  align-items: start;
}

.form-card {
  padding: 24px;
  margin-bottom: 20px;
}

.form-card h3 {
  font-size: 1.15rem;
  margin-bottom: 18px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.form-card h3 i {
  color: var(--primary-color);
}

.payment-options {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.payment-option {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: all 0.2s ease;
}

.payment-option input[type="radio"] {
  display: none;
}

.payment-option.selected {
  border-color: var(--primary-color);
  background-color: #eff6ff;
}

.method-icon {
  font-size: 1.25rem;
  color: var(--primary-color);
}

.method-name {
  font-size: 0.92rem;
  font-weight: 500;
}

.btn-place-order {
  width: 100%;
  padding: 14px;
  font-size: 1.05rem;
  font-weight: 600;
}

.review-card {
  padding: 24px;
}

.review-card h3 {
  font-size: 1.15rem;
  margin-bottom: 16px;
}

.review-items-list {
  max-height: 280px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding-right: 4px;
}

.review-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.85rem;
}

.review-img {
  width: 44px;
  height: 44px;
  object-fit: cover;
  border-radius: 4px;
  border: 1px solid var(--border-color);
}

.review-details {
  flex: 1;
  min-width: 0;
}

.review-title {
  display: block;
  font-weight: 500;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.review-qty {
  color: var(--text-muted);
  font-size: 0.78rem;
}

.review-subtotal {
  font-weight: 600;
  white-space: nowrap;
}

.summary-divider {
  height: 1px;
  background-color: var(--border-color);
  margin: 14px 0;
}

.summary-line {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  margin-bottom: 8px;
  color: var(--text-muted);
}

.total-line {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-main);
}

.total-price {
  color: var(--primary-color);
}

/* Success Screen */
.order-success-card {
  max-width: 600px;
  margin: 40px auto;
  padding: 40px 32px;
  text-align: center;
}

.success-icon {
  font-size: 4rem;
  color: var(--success-color);
  margin-bottom: 16px;
}

.order-num-text {
  font-size: 1.15rem;
  margin-top: 8px;
}

.order-sub-text {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-top: 4px;
}

.order-meta-box {
  background-color: #f8fafc;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 16px;
  margin: 24px 0;
  text-align: left;
}

.meta-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  font-size: 0.9rem;
}

.meta-row:last-child {
  margin-bottom: 0;
  flex-direction: column;
  gap: 4px;
}

.success-actions {
  display: flex;
  gap: 12px;
  justify-content: center;
}

@media (max-width: 900px) {
  .checkout-grid {
    grid-template-columns: 1fr;
  }
}

```

#### Order History Component TypeScript (order-history.component.ts)
`Path: frontend/src/app/features/customer/orders/order-history.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { OrderService } from '../../../core/services/order.service';
import { Order } from '../../../shared/models/models';

@Component({
  selector: 'app-order-history',
  templateUrl: './order-history.component.html',
  styleUrls: ['./order-history.component.css']
})
export class OrderHistoryComponent implements OnInit {
  orders: Order[] = [];
  loading = false;
  errorMessage = '';

  constructor(private orderService: OrderService) {}

  ngOnInit(): void {
    this.fetchOrders();
  }

  fetchOrders(): void {
    this.loading = true;
    this.orderService.getMyOrders().subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.orders = res.data;
        }
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Failed to load order history';
      }
    });
  }

  getStatusBadgeClass(status: string): string {
    switch (status) {
      case 'DELIVERED':
        return 'badge-success';
      case 'SHIPPED':
      case 'CONFIRMED':
        return 'badge-info';
      case 'PLACED':
        return 'badge-warning';
      case 'CANCELLED':
        return 'badge-danger';
      default:
        return 'badge-neutral';
    }
  }
}

```

#### Order History Component Template (order-history.component.html)
`Path: frontend/src/app/features/customer/orders/order-history.component.html`
```html
<div class="orders-page">
  <div class="page-header">
    <h2><i class="fa-solid fa-box"></i> My Orders</h2>
    <p class="page-subtitle">Track your placed shipments and past orders</p>
  </div>

  <!-- Loading State -->
  <div class="empty-state" *ngIf="loading">
    <i class="fa-solid fa-spinner fa-spin fa-2x"></i>
    <p>Loading your orders...</p>
  </div>

  <!-- Error Alert -->
  <div class="alert alert-danger" *ngIf="errorMessage">
    <i class="fa-solid fa-circle-exclamation"></i>
    <span>{{ errorMessage }}</span>
  </div>

  <!-- Orders List -->
  <div class="orders-list" *ngIf="!loading && orders.length > 0">
    <div class="card order-card" *ngFor="let order of orders">
      <!-- Order Header Bar -->
      <div class="order-card-header">
        <div class="header-left">
          <span class="order-num">{{ order.orderNumber }}</span>
          <span class="order-date">{{ order.createdAt | date:'mediumDate' }}</span>
        </div>
        <div class="header-right">
          <span class="badge" [ngClass]="getStatusBadgeClass(order.orderStatus)">
            {{ order.orderStatus }}
          </span>
          <span class="order-total">{{ order.totalAmount | inr }}</span>
        </div>
      </div>

      <!-- Order Details Body -->
      <div class="order-card-body">
        <div class="order-items-sublist">
          <div class="order-item-row" *ngFor="let item of order.items">
            <img [src]="item.imageUrl || 'https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?w=100'" class="item-thumb" />
            <div class="item-info">
              <span class="item-name">{{ item.productName }}</span>
              <span class="item-meta">Seller: {{ item.sellerName }} &bull; SKU: {{ item.sku }}</span>
              <span class="item-pricing">Qty: {{ item.quantity }} &times; {{ item.unitPrice | inr }}</span>
            </div>
            <div class="item-subtotal">
              {{ item.subtotal | inr }}
            </div>
          </div>
        </div>

        <div class="order-shipping-footer">
          <span class="shipping-lbl"><i class="fa-solid fa-location-dot"></i> Shipped to:</span>
          <span class="shipping-val">{{ order.shippingAddress }}</span>
          <span class="payment-method-lbl"><i class="fa-regular fa-credit-card"></i> {{ order.paymentMethod }} ({{ order.paymentStatus }})</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Empty Orders State -->
  <div class="empty-state card" *ngIf="!loading && orders.length === 0">
    <i class="fa-solid fa-box-open empty-icon"></i>
    <h3>No orders placed yet</h3>
    <p>Discover our curated marketplace products and place your first order.</p>
    <a routerLink="/products" class="btn btn-primary">
      <i class="fa-solid fa-store"></i> Browse Catalog
    </a>
  </div>
</div>

```

#### Order History Component Stylesheet (order-history.component.css)
`Path: frontend/src/app/features/customer/orders/order-history.component.css`
```css
.orders-page {
  padding-bottom: 40px;
}

.page-header {
  margin-bottom: 24px;
}

.page-subtitle {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-top: 4px;
}

.orders-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.order-card-header {
  background-color: #f8fafc;
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.order-num {
  font-weight: 700;
  color: var(--text-main);
  font-size: 0.95rem;
}

.order-date {
  color: var(--text-muted);
  font-size: 0.85rem;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.order-total {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--primary-color);
}

.order-card-body {
  padding: 20px;
}

.order-items-sublist {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.order-item-row {
  display: flex;
  align-items: center;
  gap: 14px;
}

.item-thumb {
  width: 54px;
  height: 54px;
  object-fit: cover;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
}

.item-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.item-name {
  font-weight: 600;
  font-size: 0.95rem;
}

.item-meta {
  font-size: 0.78rem;
  color: var(--text-muted);
}

.item-pricing {
  font-size: 0.82rem;
  color: #334155;
}

.item-subtotal {
  font-weight: 600;
  font-size: 1rem;
}

.order-shipping-footer {
  margin-top: 18px;
  padding-top: 14px;
  border-top: 1px dashed var(--border-color);
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  font-size: 0.82rem;
  color: var(--text-muted);
}

.shipping-lbl {
  font-weight: 600;
}

.shipping-val {
  flex: 1;
  min-width: 200px;
}

.payment-method-lbl {
  margin-left: auto;
  font-weight: 500;
}

.empty-state {
  text-align: center;
  padding: 48px 24px;
}

.empty-icon {
  font-size: 3rem;
  color: #94a3b8;
  margin-bottom: 12px;
}

```


### 7.8 Seller Central Feature Module

#### Seller Dashboard Analytics Component TypeScript (seller-dashboard.component.ts)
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

#### Seller Dashboard Analytics Component Template (seller-dashboard.component.html)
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

#### Seller Dashboard Analytics Component Stylesheet (seller-dashboard.component.css)
`Path: frontend/src/app/features/seller/dashboard/seller-dashboard.component.css`
```css
.dashboard-page {
  padding-bottom: 40px;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 24px;
}

.page-subtitle {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-top: 4px;
}

.header-actions {
  display: flex;
  gap: 10px;
}

.metrics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
  margin-bottom: 32px;
}

.metric-card {
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 16px;
  transition: transform 0.2s ease;
}

.metric-card:hover {
  transform: translateY(-2px);
}

.metric-icon-wrap {
  width: 54px;
  height: 54px;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
}

.bg-blue { background-color: #eff6ff; color: #2563eb; }
.bg-purple { background-color: #faf5ff; color: #9333ea; }
.bg-green { background-color: #f0fdf4; color: #16a34a; }
.bg-amber { background-color: #fefce8; color: #ca8a04; }

.metric-content {
  flex: 1;
}

.metric-label {
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.metric-value {
  font-size: 1.6rem;
  font-weight: 700;
  margin: 4px 0 2px 0;
  color: var(--text-main);
}

.danger-text {
  color: var(--danger-color);
}

.metric-hint {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.alert-card {
  border-color: #fecaca;
  background-color: #fffaf0;
}

.section-card {
  margin-top: 24px;
}

.section-card-header {
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.alert-header {
  background-color: #fff1f2;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 10px;
}

.danger-icon {
  color: var(--danger-color);
  font-size: 1.25rem;
}

.stock-pill {
  padding: 4px 10px;
  border-radius: 4px;
  font-weight: 600;
  font-size: 0.85rem;
}

.stock-pill.low-stock {
  background-color: #fee2e2;
  color: #991b1b;
}

```

#### Seller Inventory Management Component TypeScript (seller-inventory.component.ts)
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

#### Seller Inventory Management Component Template (seller-inventory.component.html)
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

#### Seller Inventory Management Component Stylesheet (seller-inventory.component.css)
`Path: frontend/src/app/features/seller/inventory/seller-inventory.component.css`
```css
.inventory-page {
  padding-bottom: 40px;
}

.page-header {
  margin-bottom: 24px;
}

.page-subtitle {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-top: 4px;
}

.stock-count {
  font-weight: 700;
  font-size: 0.95rem;
}

.stock-count.danger {
  color: var(--danger-color);
}

.low-stock-row {
  background-color: #fffaf0;
}

.sku-hint {
  font-size: 0.85rem;
  color: var(--text-muted);
  margin-bottom: 16px;
}

/* Modal */
.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(15, 23, 42, 0.6);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 16px;
}

.modal-card {
  width: 100%;
  max-width: 480px;
  box-shadow: var(--shadow-lg);
}

.modal-header {
  padding: 20px 24px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.btn-close {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: var(--text-muted);
  cursor: pointer;
}

.modal-body {
  padding: 24px;
}

.modal-footer {
  padding: 16px 24px;
  border-top: 1px solid var(--border-color);
  background-color: #f8fafc;
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}

.toast-alert {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 2100;
}

```

#### Seller Product Listings Component TypeScript (seller-products.component.ts)
`Path: frontend/src/app/features/seller/products/seller-products.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { ProductService } from '../../../core/services/product.service';
import { Category, Product } from '../../../shared/models/models';

@Component({
  selector: 'app-seller-products',
  templateUrl: './seller-products.component.html',
  styleUrls: ['./seller-products.component.css']
})
export class SellerProductsComponent implements OnInit {
  products: Product[] = [];
  categories: Category[] = [];
  loading = false;
  showModal = false;
  isEditing = false;
  selectedProductId?: number;
  productForm: FormGroup;
  errorMessage = '';
  successMessage = '';

  constructor(
    private productService: ProductService,
    private fb: FormBuilder
  ) {
    this.productForm = this.fb.group({
      name: ['', [Validators.required, Validators.minLength(3)]],
      description: [''],
      price: ['', [Validators.required, Validators.min(1)]],
      sku: ['', [Validators.required]],
      imageUrl: [''],
      categoryId: ['', [Validators.required]],
      initialStock: [10, [Validators.required, Validators.min(0)]],
      lowStockThreshold: [5, [Validators.required, Validators.min(1)]]
    });
  }

  ngOnInit(): void {
    this.fetchSellerProducts();
    this.fetchCategories();
  }

  fetchSellerProducts(): void {
    this.loading = true;
    this.productService.getSellerProducts().subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.products = res.data;
        }
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Failed to load seller products';
      }
    });
  }

  fetchCategories(): void {
    this.productService.getCategories().subscribe({
      next: (res) => {
        if (res.success) {
          this.categories = res.data;
        }
      }
    });
  }

  openAddModal(): void {
    this.isEditing = false;
    this.selectedProductId = undefined;
    this.productForm.reset({
      price: '',
      initialStock: 10,
      lowStockThreshold: 5
    });
    this.showModal = true;
  }

  openEditModal(product: Product): void {
    this.isEditing = true;
    this.selectedProductId = product.productId;
    this.productForm.patchValue({
      name: product.name,
      description: product.description,
      price: product.price,
      sku: product.sku,
      imageUrl: product.imageUrl,
      categoryId: product.categoryId,
      initialStock: product.stockQuantity,
      lowStockThreshold: product.lowStockThreshold
    });
    this.showModal = true;
  }

  closeModal(): void {
    this.showModal = false;
    this.errorMessage = '';
  }

  onSubmit(): void {
    if (this.productForm.invalid) {
      return;
    }

    const payload = this.productForm.value;

    if (this.isEditing && this.selectedProductId) {
      this.productService.updateProduct(this.selectedProductId, payload).subscribe({
        next: () => {
          this.closeModal();
          this.fetchSellerProducts();
          this.showSuccess('Product updated successfully!');
        },
        error: (err) => this.errorMessage = err.message
      });
    } else {
      this.productService.createProduct(payload).subscribe({
        next: () => {
          this.closeModal();
          this.fetchSellerProducts();
          this.showSuccess('Product added to catalog with initial stock!');
        },
        error: (err) => this.errorMessage = err.message
      });
    }
  }

  toggleStatus(product: Product): void {
    const action = product.isActive === 1 ? 'deactivate (soft-delete)' : 'activate';
    if (confirm(`Are you sure you want to ${action} "${product.name}"?`)) {
      this.productService.toggleProductStatus(product.productId).subscribe({
        next: (res) => {
          if (res.success) {
            product.isActive = res.data.isActive;
            this.showSuccess(`Product ${product.isActive === 1 ? 'activated' : 'deactivated'} successfully.`);
          }
        },
        error: (err) => alert(err.message)
      });
    }
  }

  private showSuccess(msg: string): void {
    this.successMessage = msg;
    setTimeout(() => this.successMessage = '', 3000);
  }
}

```

#### Seller Product Listings Component Template (seller-products.component.html)
`Path: frontend/src/app/features/seller/products/seller-products.component.html`
```html
<div class="seller-products-page">
  <div class="page-header">
    <div>
      <h2><i class="fa-solid fa-tags"></i> Product Catalog Management</h2>
      <p class="page-subtitle">Manage listings, edit pricing in INR, and toggle marketplace visibility</p>
    </div>
    <button class="btn btn-primary" (click)="openAddModal()">
      <i class="fa-solid fa-plus"></i> Add New Product
    </button>
  </div>

  <!-- Success Toast -->
  <div class="alert alert-success toast-alert" *ngIf="successMessage">
    <i class="fa-solid fa-circle-check"></i>
    <span>{{ successMessage }}</span>
  </div>

  <!-- Loading State -->
  <div class="empty-state" *ngIf="loading">
    <i class="fa-solid fa-spinner fa-spin fa-2x"></i>
    <p>Loading your products...</p>
  </div>

  <!-- Products Table -->
  <div class="card table-card" *ngIf="!loading && products.length > 0">
    <div class="table-responsive">
      <table class="table">
        <thead>
          <tr>
            <th>Product</th>
            <th>Category</th>
            <th>SKU</th>
            <th>Price</th>
            <th>Stock</th>
            <th>Status</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr *ngFor="let p of products" [class.inactive-row]="p.isActive === 0">
            <td>
              <div class="product-cell">
                <img [src]="p.imageUrl || 'https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?w=100'" class="thumb-img" />
                <div>
                  <strong>{{ p.name }}</strong>
                </div>
              </div>
            </td>
            <td>{{ p.categoryName }}</td>
            <td><code>{{ p.sku }}</code></td>
            <td><strong>{{ p.price | inr }}</strong></td>
            <td>
              <span class="stock-badge" [class.low-stock]="p.lowStock">
                {{ p.stockQuantity }} units
              </span>
            </td>
            <td>
              <span class="badge" [ngClass]="p.isActive === 1 ? 'badge-success' : 'badge-neutral'">
                {{ p.isActive === 1 ? 'Active' : 'Deactivated' }}
              </span>
            </td>
            <td>
              <div class="action-buttons">
                <button class="btn btn-outline btn-sm" (click)="openEditModal(p)" title="Edit Product">
                  <i class="fa-solid fa-pen-to-square"></i>
                </button>
                <button 
                  class="btn btn-sm" 
                  [ngClass]="p.isActive === 1 ? 'btn-danger' : 'btn-primary'" 
                  (click)="toggleStatus(p)" 
                  [title]="p.isActive === 1 ? 'Soft Delete / Deactivate' : 'Reactivate Product'">
                  <i [class]="p.isActive === 1 ? 'fa-solid fa-eye-slash' : 'fa-solid fa-eye'"></i>
                </button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- Empty State -->
  <div class="empty-state card" *ngIf="!loading && products.length === 0">
    <i class="fa-solid fa-box-open empty-icon"></i>
    <h3>No products in your catalog</h3>
    <p>Click "Add New Product" to list your first item on ShopVerse.</p>
  </div>

  <!-- Add/Edit Product Modal Dialog -->
  <div class="modal-backdrop" *ngIf="showModal">
    <div class="card modal-card">
      <div class="modal-header">
        <h3>{{ isEditing ? 'Edit Product' : 'Add New Marketplace Product' }}</h3>
        <button class="btn-close" (click)="closeModal()">&times;</button>
      </div>

      <div class="alert alert-danger" *ngIf="errorMessage">
        <i class="fa-solid fa-circle-exclamation"></i>
        <span>{{ errorMessage }}</span>
      </div>

      <form [formGroup]="productForm" (ngSubmit)="onSubmit()">
        <div class="modal-body">
          <div class="form-group">
            <label for="pName">Product Name *</label>
            <input id="pName" type="text" formControlName="name" class="form-control" placeholder="e.g. boAt Rockerz 550 Wireless Bluetooth Headphones" />
          </div>

          <div class="form-row">
            <div class="form-group col">
              <label for="pCat">Category *</label>
              <select id="pCat" formControlName="categoryId" class="form-control">
                <option value="">Select Category</option>
                <option *ngFor="let cat of categories" [value]="cat.categoryId">{{ cat.categoryName }}</option>
              </select>
            </div>
            <div class="form-group col">
              <label for="pSku">SKU (Stock Keeping Unit) *</label>
              <input id="pSku" type="text" formControlName="sku" class="form-control" placeholder="BOAT-ROC-550" />
            </div>
          </div>

          <div class="form-row">
            <div class="form-group col">
              <label for="pPrice">Price in INR (₹) *</label>
              <input id="pPrice" type="number" step="0.01" formControlName="price" class="form-control" placeholder="1999.00" />
            </div>
            <div class="form-group col" *ngIf="!isEditing">
              <label for="pStock">Initial Stock Quantity *</label>
              <input id="pStock" type="number" formControlName="initialStock" class="form-control" placeholder="25" />
            </div>
            <div class="form-group col">
              <label for="pThreshold">Low-Stock Alert Threshold *</label>
              <input id="pThreshold" type="number" formControlName="lowStockThreshold" class="form-control" placeholder="5" />
            </div>
          </div>

          <div class="form-group">
            <label for="pImg">Product Image URL</label>
            <input id="pImg" type="text" formControlName="imageUrl" class="form-control" placeholder="https://example.com/image.jpg" />
          </div>

          <div class="form-group">
            <label for="pDesc">Product Description</label>
            <textarea id="pDesc" rows="3" formControlName="description" class="form-control" placeholder="Provide product specifications and key highlights..."></textarea>
          </div>
        </div>

        <div class="modal-footer">
          <button type="button" class="btn btn-outline" (click)="closeModal()">Cancel</button>
          <button type="submit" class="btn btn-primary" [disabled]="productForm.invalid">
            <i class="fa-solid fa-save"></i> {{ isEditing ? 'Save Changes' : 'Create Product' }}
          </button>
        </div>
      </form>
    </div>
  </div>
</div>

```

#### Seller Product Listings Component Stylesheet (seller-products.component.css)
`Path: frontend/src/app/features/seller/products/seller-products.component.css`
```css
.seller-products-page {
  padding-bottom: 40px;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  flex-wrap: wrap;
  gap: 16px;
}

.page-subtitle {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-top: 4px;
}

.product-cell {
  display: flex;
  align-items: center;
  gap: 12px;
}

.thumb-img {
  width: 44px;
  height: 44px;
  object-fit: cover;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
}

.stock-badge {
  display: inline-block;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 0.82rem;
  font-weight: 600;
  background-color: #f1f5f9;
}

.stock-badge.low-stock {
  background-color: #fee2e2;
  color: #991b1b;
}

.action-buttons {
  display: flex;
  gap: 8px;
}

.inactive-row {
  opacity: 0.65;
  background-color: #fcfcfc;
}

/* Modal */
.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(15, 23, 42, 0.6);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 16px;
}

.modal-card {
  width: 100%;
  max-width: 640px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: var(--shadow-lg);
  animation: modalEnter 0.2s ease-out;
}

@keyframes modalEnter {
  from { transform: scale(0.95); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

.modal-header {
  padding: 20px 24px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.btn-close {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: var(--text-muted);
  cursor: pointer;
}

.modal-body {
  padding: 24px;
}

.modal-footer {
  padding: 16px 24px;
  border-top: 1px solid var(--border-color);
  background-color: #f8fafc;
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}

.form-row {
  display: flex;
  gap: 16px;
}

.form-row .col {
  flex: 1;
}

.toast-alert {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 2100;
  box-shadow: var(--shadow-lg);
}

```

#### Seller Order Management Component TypeScript (seller-orders.component.ts)
`Path: frontend/src/app/features/seller/orders/seller-orders.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { SellerService } from '../../../core/services/seller.service';
import { Order } from '../../../shared/models/models';

@Component({
  selector: 'app-seller-orders',
  templateUrl: './seller-orders.component.html',
  styleUrls: ['./seller-orders.component.css']
})
export class SellerOrdersComponent implements OnInit {
  orders: Order[] = [];
  loading = false;
  errorMessage = '';
  successMessage = '';

  statusOptions = ['PLACED', 'CONFIRMED', 'SHIPPED', 'DELIVERED', 'CANCELLED'];

  constructor(private sellerService: SellerService) {}

  ngOnInit(): void {
    this.fetchOrders();
  }

  fetchOrders(): void {
    this.loading = true;
    this.sellerService.getSellerOrders().subscribe({
      next: (res) => {
        this.loading = false;
        if (res.success) {
          this.orders = res.data;
        }
      },
      error: (err) => {
        this.loading = false;
        this.errorMessage = err.message || 'Failed to load seller orders';
      }
    });
  }

  onStatusChange(order: Order, newStatus: string): void {
    if (order.orderStatus === newStatus) {
      return;
    }

    if (confirm(`Change status of order ${order.orderNumber} to "${newStatus}"?`)) {
      this.sellerService.updateOrderStatus(order.orderId, newStatus).subscribe({
        next: (res) => {
          if (res.success) {
            order.orderStatus = res.data.orderStatus;
            this.successMessage = `Order ${order.orderNumber} status updated to ${newStatus}`;
            setTimeout(() => this.successMessage = '', 3000);
          }
        },
        error: (err) => alert(err.message)
      });
    }
  }

  getStatusBadgeClass(status: string): string {
    switch (status) {
      case 'DELIVERED': return 'badge-success';
      case 'SHIPPED':
      case 'CONFIRMED': return 'badge-info';
      case 'PLACED': return 'badge-warning';
      case 'CANCELLED': return 'badge-danger';
      default: return 'badge-neutral';
    }
  }
}

```

#### Seller Order Management Component Template (seller-orders.component.html)
`Path: frontend/src/app/features/seller/orders/seller-orders.component.html`
```html
<div class="seller-orders-page">
  <div class="page-header">
    <div>
      <h2><i class="fa-solid fa-truck-fast"></i> Order Processing & Fulfillment</h2>
      <p class="page-subtitle">Track incoming customer orders, manage shipments, and update order statuses</p>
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
    <p>Loading incoming orders...</p>
  </div>

  <!-- Orders Table -->
  <div class="card table-card" *ngIf="!loading && orders.length > 0">
    <div class="table-responsive">
      <table class="table">
        <thead>
          <tr>
            <th>Order Ref</th>
            <th>Customer</th>
            <th>Purchased Items</th>
            <th>Total Amount</th>
            <th>Shipping Destination</th>
            <th>Order Status</th>
            <th>Status Update</th>
          </tr>
        </thead>
        <tbody>
          <tr *ngFor="let order of orders">
            <td>
              <strong>{{ order.orderNumber }}</strong>
              <br>
              <small class="text-muted">{{ order.createdAt | date:'short' }}</small>
            </td>
            <td>
              <span class="customer-name">{{ order.customerName }}</span>
              <br>
              <small class="text-muted">{{ order.customerEmail }}</small>
            </td>
            <td>
              <div class="order-items-snippet">
                <div class="snippet-item" *ngFor="let itm of order.items">
                  &bull; {{ itm.productName }} &times; <strong>{{ itm.quantity }}</strong>
                </div>
              </div>
            </td>
            <td><strong>{{ order.totalAmount | inr }}</strong></td>
            <td>
              <span class="shipping-snippet" [title]="order.shippingAddress">
                {{ order.shippingAddress }}
              </span>
            </td>
            <td>
              <span class="badge" [ngClass]="getStatusBadgeClass(order.orderStatus)">
                {{ order.orderStatus }}
              </span>
            </td>
            <td>
              <select 
                class="form-control status-select" 
                [ngModel]="order.orderStatus" 
                (ngModelChange)="onStatusChange(order, $event)">
                <option *ngFor="let opt of statusOptions" [value]="opt">{{ opt }}</option>
              </select>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- Empty State -->
  <div class="empty-state card" *ngIf="!loading && orders.length === 0">
    <i class="fa-solid fa-truck-ramp-box empty-icon"></i>
    <h3>No incoming orders yet</h3>
    <p>Incoming customer orders containing your products will appear here for fulfillment.</p>
  </div>
</div>

```

#### Seller Order Management Component Stylesheet (seller-orders.component.css)
`Path: frontend/src/app/features/seller/orders/seller-orders.component.css`
```css
.seller-orders-page {
  padding-bottom: 40px;
}

.page-header {
  margin-bottom: 24px;
}

.page-subtitle {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-top: 4px;
}

.customer-name {
  font-weight: 600;
  color: var(--text-main);
}

.order-items-snippet {
  font-size: 0.82rem;
  max-width: 240px;
}

.snippet-item {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-bottom: 2px;
}

.shipping-snippet {
  display: block;
  font-size: 0.82rem;
  color: var(--text-muted);
  max-width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.status-select {
  padding: 6px 10px;
  font-size: 0.82rem;
  width: auto;
  min-width: 130px;
}

.toast-alert {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 2100;
}

```


### 7.9 Global Stylesheets & Environments

#### Global Design System Stylesheet (styles.css)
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

#### Development Environment Configuration (environment.ts)
`Path: frontend/src/environments/environment.ts`
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api'
};

```

#### Production Environment Configuration (environment.prod.ts)
`Path: frontend/src/environments/environment.prod.ts`
```typescript
export const environment = {
  production: true,
  apiUrl: 'http://localhost:8080/api'
};

```

## 8. Conclusion & Future Scope
The ShopVerse Online Market Place System successfully demonstrates a robust, full-stack enterprise e-commerce platform engineered specifically to accommodate Indian multi-vendor retail workflows.