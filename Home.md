## Entity Relationship Diagram

[[/images/ER.png]]

Where:
* users: Represents the users on the system. This entity matches the Spring Security specification for storing users.
* authorities: Represents the roles associated with each user. This entity matches the Spring Security specification for storing roles.
* list: Represents a shopping list. A shopping list can contain multiple items and can be shared among multiple users.
* item: Represents an item on a given shopping list.

## Workflows

### Create User

[[/images/create_user_diag.png]]
