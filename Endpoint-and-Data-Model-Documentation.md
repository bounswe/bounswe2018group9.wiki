This document explains the current situation regarding our data models and endpoints. The document will be updated with changes over time.

# **1. Data Models**

## 1.1. User
### 1.1.1. Fields
**1.1.1.1** E-mail:
* **Name :** email
* **Type :** String
* **Required :** True
* **Unique :** True

**1.1.1.2.** First name:
* **Name :** firstName
* **Type :** String
* **Required :** True
* **Unique :** False

**1.1.1.3.** Last name:
* **Name :** lastName
* **Type :** String
* **Required :** True
* **Unique :** False

**1.1.1.4.** Password:
* **Name :** password
* **Type :** String
* **Required :** True
* **Unique :** False
    *Comments:*_Password is hashed before saving or comparing_