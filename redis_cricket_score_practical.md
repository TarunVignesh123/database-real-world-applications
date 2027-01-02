# Redis Practical – Live Cricket Scores System

## Database Type
Key-Value Database

## Project
Live Cricket Scores System

## 1. CREATE – Save Cricket Score

SET match:IND:score "India 150/3"

## 2. READ – Retrieve Score

GET match:IND:score

Output: India 150/3

## 3. CREATE – Save Match Details

HSET match:IND:details team "India" score "150/3" overs "18.2"

## 4. READ – Retrieve Match Details

HGETALL match:IND:details

## 5. UPDATE – Update Score

HSET match:IND:details score "165/3"

## 6. DELETE – Delete Old Score

DEL match:IND:score

## 7. Verify Delete

EXISTS match:IND:score

Output: 0

## Result
Successfully performed CRUD operations using Redis CLI.