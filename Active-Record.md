# Active Record

Active Record the M in MVC. It manages data in an ORM (Object Relational Mapping) system.

ORM systems convert application data to tables in a relational database management system.
Using ORM, properties and relationships of objects can be stored in databases without writing SQL statements directly.

Active Record converts Ruby into SQL commands.

## Creating Active Record Models

To create an Active Record model, subclass the `ApplicationRecord` class:
```
class Product < ApplicationRecord
end
```
This will create a `Product` model.