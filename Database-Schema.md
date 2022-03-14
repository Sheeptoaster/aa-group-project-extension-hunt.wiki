
![Extension Hunt](https://user-images.githubusercontent.com/6503151/158205372-7dd79c8e-5735-4edc-a3d6-236fb2559107.png)

# Users Table
|                | Users      |          |
|----------------|------------|----------|
| id             | INT        | PK       |
| firstName      | STRING(50) | NOT NULL |
| lastName       | STRING(50) | NOT NULL |
| username       | STRING(50) | NOT NULL |
| email          | STRING(100)| NOT NULL |
| bio            | TEXT       |          |
| hashedPassword | TEXT       | NOT NULL |
| avatarUrl      | TEXT       |          |
| createdAt      | TIMESTAMP  | NOT NULL |
| updatedAt      | TIMESTAPM  | NOT NULL |

# Comments
|             |Comments   |                               |
|-------------|-----------|-------------------------------|
| id          | INT       | PK                            |
| content     | TEXT      | NOT NULL                      |
| extensionId | INT       | NOT NULL FK -> Extensions(id) |
| userId      | INT       | NOT NULL FK -> Users(id)      |
| createdAt   | TIMESTAMP | NOT NULL                      |
| updatedAt   | TIMESTAMP | NOT NULL                      |

# Extensions
|              | Extensions |                          |
|--------------|------------|--------------------------|
| id           | INT        | PK                       |
| upvotes      | INT        | NOT NULL                 |
| name         | STRING(50) | NOT NULL                 |
| description  | TEXT       |                          |
| ownerId      | INT        | NOT NULL FK -> Users(id) |
| iconURL      | STRING     |                          |
| slogan       | TEXT       |                          |
| extensionImg | TEXT       |                          |
| createdAt    | TIMESTAMP  | NOT NULL                 |
| updatedAt    | TIMESTAMP  | NOT NULL                 |

# ExtensionCategories
|             | ExtensionCategories |                               |
|-------------|---------------------|-------------------------------|
| id          | INT                 | PK                            |
| extensionId | INT                 | NOT NULL FK -> Extensions(id) |
| categoryId  | INT                 | NOT NULL FK -> Categories(id) |
| createdAt   | TIMESTAMP           | NOT NULL                      |
| updatedAt   | TIMESTAMP           | NOT NULL                      |

# Categories
|           |      Categories     |          |
|-----------|---------------------|----------|
| id        | INT                 | PK       |
| name      | STRING(50)          | NOT NULL |
| createdAt | TIMESTAMP           | NOT NULL |
| updatedAt | TIMESTAMP           | NOT NULL |
