```mermaid

erDiagram
users ||--|{ user_categories: ""
users ||--|{ user_questions: ""
categories ||--|{ user_categories: ""
categories ||--|{ questions: ""
categories ||--|{ category_questions: ""
questions ||--|{ category_questions: ""

    users {
        int id PK
        string name
        string email
        string password
        string phone_number
        boolean is_admin
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    categories {
        int id PK
        string name
        datetime created_at
        datetime updated_at
    }

    user_categories  {
        int user_id
        int category_id
    }

    questions {
        int id PK
        string title
        string question
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    category_questions  {
        int category_id
        int question_id
    }

```