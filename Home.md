Our plans
The main goal - simplify mock usage
``` gradle
depedencies {
   testImplementation("org.jetnrains.aws-dynamo-mock:aws-dynamo-mock:1.0")
}
```

``` kotlin
  val dynamoClient = AWSDynamoAsyncDBClient() // return our implementation of AWSAsyncDynamoDBClient
  dynamoClient.createTable(...)
  dynamoClient.putItem(...)
```   

DynamoDB API
  DDL
    - Create table
    - Drop table
  DML
    Item
     - Put
     - Get
     - Update
     - Delete
    Batch
     - BatchWriteItem
    Retrieve Data
     - Query
     - Scan
Tests suite
  Run same test against our solution and against amazon/dynamodb-local, results should be the same

