![](https://github.com/sarahckohl/assignforce-client/raw/staging/src/assets/revature_logo_250.png)
# Assignforce RESTful API
REST is a style of architecture that focuses client server independence. For this we have defined the format of the data being exchanged.

## Addresses
```
Id: Number
City: String
Name: String
State: String
Active: Boolean
```


## Batches
```
Id: Number
Name: String
endDate: String (yyyy-dd-mmThh:mm:ssZ)
startDate: String (yyyy-dd-mmThh:mm:ssZ)
Cotrainer: Number
Curriculum: Number
Address: Number
Room: Number
Trainer: Number
```


## Curricula
```
Id: Number
Name: String
isActive: Number
isCore: Number
Skills Array[Numbers]
Settings
Id: Number
Alias: String
trainersPerPage: Number
reportGrads: Number
batchLength: Number
reportIncomingGrads: Number
minBatchSize: Number
maxBatchSize: Number
trainerBreakDays: Number
defaultLocation: null
defaultBuilding: null
defaultNamePattern: String($y$m $mmm$d $c)
```

## Skills
```
Id: Number
Name: String
Active: Number
```

## Trainers
```
firstName: String
lastName: String
email: String
Active: Boolean
Resume: null
Id: Number
Skills Array[Number]
preferredLocation: Number
```
