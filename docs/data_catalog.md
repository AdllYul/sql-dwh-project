# Data Dictionary for Gold Layer
## **Overview:**
The gold layer is the business-level data representation, structured to support and reporting use cases. It consists **dimension tables** and **fact tables** for specific business metrics.

---

### 1. gold.dim_customers
* **Purpose:** Stores customer details enriched with demographic and geographic data.
* **Columns**

| Column Name | Data Type | Description |
| --- | --- | --- |
| customer_key | INT | Surrogate key uniquely identifying each customer record in the dimension table. |
| customer_id | INT | Unique numerical identifier assigned to each customer. |            
| customer_number | NVARCHAR(50) | Alphanumeric identifies customer, used to tracking and referencing.|
|   first_name | NVARCHAR(50) | First name of the customer, as recorded in the system. |
| last_name | NVARCHAR(50) | Customer's last name or family name |
| country | NVARCHAR(30) | The country of residence for the customer |
| gender | NVARCHAR(30) | The gender of the customer. | 
| marital_status | NVARCHAR(30) | The marital status of the customer |
| birthdate | DATE | The birthdate of the customer. formatted as YYYY-MM-DD |
| create| DATE | The date and time, when the customer record was created in the system. |
