![Database Overview](https://github.com/ntseng/w12-groupproject/blob/main/images/QuickDBD-Extension%20Hunt%20Diagram.png)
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
|             |Comments  |                               |
|-------------|----------|-------------------------------|
| id          | INT      | PK                            |
| text        | TEXT     | NOT NULL                      |
| extensionId | INT      | NOT NULL FK -> Extensions(id) |
| userId      | INT      | NOT NULL FK -> Users(id)      |

# Extensions
|             | Extensions |                          |
|-------------|------------|--------------------------|
| id          | INT        | PK                       |
| rating      | INT        | NOT NULL                 |
| name        | STRING(50) | NOT NULL                 |
| description | TEXT       | NOT NULL                 |
| ownerId     | INT        | NOT NULL FK -> Users(id) |

# ExtensionCategories
|             | ExtensionCategories |                               |
|-------------|---------------------|-------------------------------|
| id          | INT                 | PK                            |
| extensionId | INT                 | NOT NULL FK -> Extensions(id) |
| categoryId  | INT                 | NOT NULL FK -> Categories(id) |

# Categories
|      |      Categories     |                               |
|------|---------------------|-------------------------------|
| id   | INT                 | PK                            |
| name | STRING(50)          | NOT NULL FK -> Extensions(id) |