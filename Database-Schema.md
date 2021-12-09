# Users Table
|                | Users      |          |
|----------------|------------|----------|
| id             | INT        | PK       |
| firstName      | STRING(50) | NOT NULL |
| lastName       | STRING(50) | NOT NULL |
| userName       | STRING(50) | NOT NULL |
| email          | STRING(50) | NOT NULL |
| bio            | TEXT       |          |
| hashedPassword | TEXT       | NOT NULL |
| avatarUrl      | TEXT       |          |


# Comments
|             | Comments |                               |
|-------------|----------|-------------------------------|
| id          | INT      | PK                            |
| text        | TEXT     | NOT NULL FK -> Extensions(id) |
| extensionId | INT      | NOT NULL  (FK)                |
| userId      | INT      | NOT NULL FK -> Users(id)      |

# Extensions

# ExtensionCategories

#Categories