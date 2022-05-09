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

## `customer`

| Column       | DataType | Details     |
|--------------|----------|-------------|
| SerialId     | Int      | Pk Not Null |
| firstName    | Varchar  | Not Null    |
| lastName     | Varchar  | Not Null    |
| displayName  | Varchar  | Not Null    |
| street       | Varchar  | Not Null    |
| city         | Varchar  | Not Null    |
| state        | Varchar  | Not Null    |
| postalCode   | Varchar  | Not Null    |
| mobileNumber | Varchar  | Not Null    |
| homeNumber   | Varchar  |             |
| email        | Varchar  | Not Null    |
| company      | Varchar  |             |
| jobTitle     | Varchar  |             |
| workNumber   | Varchar  |             |

## `category`

| Column     | DataType | Details     |
|------------|----------|-------------|
| SerialId   | Int      | Pk Not Null |
| name       | Varchar  | Not Null    |
| image      | Varchar  |             |
| businessId | Int      | Not Null Fk |

## `service`

| Column      | DataType | Details     |
|-------------|----------|-------------|
| SerialId    | Int      | Pk Not Null |
| name        | Varchar  | Not Null    |
| description | Text     | Not Null    |
| image       | Varchar  |             |
| unit        | Varchar  | Not Null    |
| cost        | Int      | Not Null    |
| price       | Int      | Not Null    |
| categoryId  | Int      | Not Null FK |


## `job`

| Column     | DataType | Details     |
|------------|----------|-------------|
| SerialId   | Int      | Pk Not Null |
| fromDate   | Date     | Not Null    |
| fromTime   | Time     | Not Null    |
| toDate     | Date     | Not Null    |
| toTime     | Time     | Not Null    |
| message    | Text     |             |
| serviceId  | Int      | Not Null Fk |
| customerId | Int      | Not Null Fk |

## `jobService`

| Column    | DataType | Details     |
|-----------|----------|-------------|
| SerialId  | Int      | Pk Not Null |
| serviceId | Int      | Not Null Fk |
| jobId     | Int      | Not Null Fk |




