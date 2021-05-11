Naming convention aims to facilitate the table design and to improve the consistency in the aspect of readability and maintainability 

Furthermore, it reducing the communication cost between developer 

** credit by Jason Lin **

---

## Table name

- lowercase for all table name

    > argument: no need to press shift when typing 😉

- snake naming convention when using the above two words, like user_account

    > argument: most compatible naming strategy with other projects

- for a many-to-many associative entity, join multiple table name by an underscore and split them by reserved word **mapping**, for example

    ```sql
    table user_accnout
    table store
    table user_accnout_mapping_store
    ```

### Column name

- lowercase for all table name

    > argument: no need to press shift when typing 😉

- snake naming convention when using the above two words, like user_account

    > argument: most compatible naming strategy with other projects

- for the primary key, use `id` as name, simple as hell
- for foreign key, use id to postfix the foreign table name, for example

    ```sql
    table user_account {
    	id int [primary key]
    }

    table store {
    	user_account_id int [foreign key]
    }
    ```

### Other

- Don't over-abbreviate the name, which will cause obfuscation
- Long table/column name is not preferred, but it's still better than a meaningless name, make your trade-off