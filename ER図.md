```mermaid

erDiagram
users ||--|{ user_categories: ""
users ||--|{ questions: ""
categories ||--|{ user_categories: ""
categories ||--|{ questions: ""
categories ||--|{ category_questions: ""
questions ||--|{ category_questions: ""
quiz_answers ||--|{ users: ""
quiz_answers ||--|{ questions: ""
user_answers ||--|{ users: ""
user_answers ||--|{ questions: ""
ranks ||--|{ users: ""
ranks ||--|{ user_answers: ""
inquiries ||--|{ users: ""
inquiries ||--|{ questions: ""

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
        datetime deleted_at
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
        int category_id FK
        int user_id FK
    }

    category_questions  {
        int category_id
        int question_id
    }

   quiz_answers {
        int id PK
        string quiz_option
        boolean is_answer
        datetime created_at
        datetime updated_at
        datetime deleted_at
        int question_id FK
   }

   user_answers {
        int id PK
        string answer
        datetime created_at
        datetime updated_at
        datetime deleted_at
        int user_id FK
        int question_id FK
   }

   ranks {
        int id PK
        string rank
        datetime created_at
        datetime updated_at
        datetime deleted_at
        int user_id FK
        int user_answer_id FK
   }

   inquiries {
        int id PK
        string title
        string content
        datetime created_at
        datetime updated_at
        datetime deleted_at
        int user_id FK
        int question_id FK
   }

```