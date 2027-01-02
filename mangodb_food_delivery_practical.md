# MongoDB Practical – Food Delivery System

## Database
food_delivery

## Collections
1. restaurants
2. food_items
3. customers
4. orders

## CREATE – Insert Documents

Example – restaurants:
{
  "restaurant_name": "Spicy Hub",
  "location": "Bengaluru",
  "rating": 4.5,
  "cuisine": "Indian"
}

Example – orders:
{
  "customer_name": "Rahul",
  "food_name": "Chicken Pizza",
  "quantity": 2,
  "total_price": 500,
  "order_status": "Preparing"
}

## READ – Find Documents

Filter:
{ "order_status": "Delivered" }

## UPDATE – Update Order Status

Change Rahul's order status from Preparing to Delivered.

## DELETE – Delete Document

Deleted Priya's order document.

## Result
Successfully performed CRUD operations using MongoDB Compass.