```mermaid

erDiagram
agents ||--|{ properties: ""
agents ||--|{ inquiries: ""
inquiries ||--|{ reserves: ""

    agents {
        int id PK
        string name
        string email
        string password
        string phone_number
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    properties {
        int id PK
        string name
        datetime created_at
        datetime updated_at
        datetime deleted_at
        int agent_id FK
    }

   inquiries {
        int id PK
        string last_name
        datetime created_at
        datetime updated_at
        datetime deleted_at
        int agent_id FK
   }


   reserves {
        int id PK
        int contact_method
        int status
        datetime created_at
        datetime updated_at
        datetime deleted_at
        int inquiry_id FK
   }

```