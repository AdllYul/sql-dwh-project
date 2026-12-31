# Data Dictionary for Gold Layer
## **Overview:**
The gold layer is the business-level data representation, structured to support and reporting use cases. It consists **dimension tables** and **fact tables** for specific business metrics.

---

### 1. gold.dim_customers
* **Purpose:** Stores customer details enriched with demographic and geographic data.
* **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| customer_key | INT | Surrogate key uniquely identifying each customer record in the dimension table. |
| customer_id | INT | Unique numerical identifier assigned to each customer. |            
| customer_number | NVARCHAR(50) | Alphanumeric identifies customer, used to tracking and referencing.|
| first_name | NVARCHAR(50) | First name of the customer, as recorded in the system. |
| last_name | NVARCHAR(50) | Customer's last name or family name |
| country | NVARCHAR(30) | The country of residence for the customer. (e.g, 'Australia') |
| gender | NVARCHAR(30) | The gender of the customer.(e.g 'Male', 'Female', 'n/a') | 
| marital_status | NVARCHAR(30) | The marital status of the customer. (e.g, 'Single', 'Married' ) |
| birthdate | DATE | The birthdate of the customer. formatted as YYYY-MM-DD, (e.g, 1971-10-06) |
| create| DATE | The date and time, when the customer record was created in the system. |

### 2. gold.dim_products
* **Purpose:** Provides product details and attributes.
* **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| product_key | INT | Surrogate key uniquely identifying each product record in the dimension table. |
| product_id | INT | Unique numerical identifier assigned to each product, used for internal tracking and referencing. |
| product_number | NVARCHAR(50) | Structured alphanumeric identifies product, often used for categorization. |
| product_name | NVARCHAR(50) | Descriptive product name, including key, color, and size. | 
| category_id | NVARCHAR(30) | Unique identifier for the product's category, linking to its highest-level classification |
| category| NVARCHAR(50) | The broader classification of the product (e.g, Bikes, Components) to group related items. |
| subcategory | NVARCHAR(50) | More detailed classification of the product within the category, such as product type. |
| maintenance_required | NVARCHAR(30) | Indicated whether the product requires maintenance(e.g, 'Yes', 'No'). |
| cost | INT | The base price of the product, measured in monetary unit. |
| product_line| NVARCHAR(30)| The specific product line, series(e.g, Mountain, Road). | 
| start_date | DATE |  The date when the product became available for sale or use. |

### 3. gold.fact_sales
* **Purpose:** Stores transactional sales data for analytical purposes.
* ****




