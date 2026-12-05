# C4 Level 4: Code, the data models

This level shows the three Mongoose models, the core domain of the store. It is for developers.
Only fields and relations that the schemas define are shown. Types are simplified.

```mermaid
classDiagram
    class User {
        +string name
        +string email
        +string password (bcrypt hash)
        +date createdAt
    }
    class Product {
        +string name
        +string description
        +number price
        +string imageUrl
        +string category
        +number stock
    }
    class Order {
        +OrderStatus status
        +number itemsPrice
        +number totalPrice
        +date createdAt
    }
    class OrderItem {
        +string name
        +number price
        +number quantity
    }
    class ShippingAddress {
        +string fullName
        +string addressLine1
        +string city
        +string state
        +string postalCode
        +string country
        +string phone
    }
    User "1" --> "*" Order : places
    Order "1" *-- "1..*" OrderItem : contains
    Order "1" *-- "1" ShippingAddress : ships to
    OrderItem "*" --> "1" Product : refers to by id
```

## Elements

| Element | Type | Source path | Notes |
|---------|------|-------------|-------|
| User | Model | `server/models/User.js` | Email is unique and stored in lower case. The password is hashed before save and is not returned by default. |
| Product | Model | `server/models/Product.js` | Stock cannot be negative. Name and category are indexed. |
| Order | Model | `server/models/Order.js` | Status values: `pending`, `processing`, `shipped`, `delivered`, `cancelled`. New orders are `pending`. |
| OrderItem | Embedded schema | `server/models/Order.js` | Keeps the product name and price at purchase time. |
| ShippingAddress | Embedded schema | `server/models/Order.js` | Required: full name, address line 1, city, state, postal code, country. Phone is optional on the server. |

## Relationships

| From | To | Description | Notes |
|------|----|-------------|-------|
| User | Order | Places | Each order stores the user id. |
| Order | OrderItem | Contains | One or more items. |
| Order | ShippingAddress | Ships to | Stored inside the order. |
| OrderItem | Product | Refers to | Stored as a product id. The name and price are copied into the item. |

**Evidence:** `server/models/User.js`, `server/models/Product.js`, `server/models/Order.js`
