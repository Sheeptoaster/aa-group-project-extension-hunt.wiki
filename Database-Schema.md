
![Extension Hunt (1)](https://user-images.githubusercontent.com/6503151/159335142-f6284b51-57c4-4795-9580-1e13356954ec.png)

# Users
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

# ExtensionUpvotes
|             | ExtensionUpvotes |                               |
|-------------|------------------|-------------------------------|
| id          | INT              | PK                            |
| extensionId | INT              | NOT NULL FK -> Extensions(id) |
| userId      | INT              | NOT NULL FK -> Users(id)      |
| createdAt   | TIMESTAMP        | NOT NULL                      |
| updatedAt   | TIMESTAMP        | NOT NULL                      |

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
