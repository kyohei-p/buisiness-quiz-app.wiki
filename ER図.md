```mermaid

erDiagram
users ||--|{ user_categories: ""
users ||--|{ questions: ""
categories ||--|{ user_categories: ""
categories ||--|{ questions: ""
categories ||--|{ category_questions: ""
questions ||--|{ category_questions: ""
answers ||--|{ users: ""
answers ||--|{ questions: ""
user_answers ||--|{ users: ""
user_answers ||--|{ questions: ""
ranks ||--|{ users: ""
ranks ||--|{ user_answers: ""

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
    }

    category_questions  {
        int category_id
        int question_id
    }

   answers {
        int id PK
        string quiz_option
        boolean is_answer
        datetime created_at
        datetime updated_at
        datetime deleted_at
   }

   user_answers {
        int id PK
        string answer
        datetime created_at
        datetime updated_at
        datetime deleted_at
   }

   ranks {
        int id PK
        string answer
        datetime created_at
        datetime updated_at
        datetime deleted_at
   }

   

```