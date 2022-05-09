<img width="1278" alt="Screen Shot 2022-05-09 at 1 56 10 PM" src="https://user-images.githubusercontent.com/95773936/167497093-5da929b2-a7b2-4b2c-bc09-257c8c49a7f3.png">

# **Database Schema**

## `users`

| Column         | DataType | Details     |
|----------------|----------|-------------|
| SerialId       | Int      | Pk Not Null |
| firstName      | Varchar  | Not Null    |
| lastName       | Varchar  | Not Null    |
| email          | Varchar  | Not Null    |
| hashedPassword | Varchar  | Not Null    |
| role           | Varchar  | Not Null    |
| businessId     | Int      | Not Null FK |
| dateJoined     | Date     | Not Null    |
| lastLogin      | Date     | Not Null    |
| userColor      | Varchar  | Not Null    |


## `business`

| Column     | DataType | Details     |
|------------|----------|-------------|
| SerialId   | Int      | Pk Not Null |
| name       | Varchar  |             |
| street     | Varchar  |             |
| city       | Varchar  |             |
| state      | Varchar  |             |
| postalCode | Varchar  |             |
| websiteUrl | Varchar  |             |
| email      | Varchar  |             |
| licenseNum | Varchar  |             |
| logo       | Varchar  |             |
| profile    | text     |             |
| message    | text     |             |
| userId     | Int      | Not Null Fk |


