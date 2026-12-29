# 📘 Assignment: Working with MongoDB

## 🎯 Objective

Use Python and MongoDB to store and manage document-based data. You will connect to a database, insert and query documents, and update or delete records with filters.

## 📝 Tasks

### 🛠️ Connect to MongoDB

#### Description
Create a Python script that connects to a MongoDB server using PyMongo. Install PyMongo and read the connection URI from the `MONGODB_URI` environment variable; for a local MongoDB server, use `mongodb://localhost:27017`.

```bash
python -m pip install pymongo
```

#### Requirements
Completed program should:

- Connect to MongoDB with `MongoClient` using the configured URI
- Select a database named `school_store` and a collection named `products`
- Avoid hard-coding credentials or connection secrets in the script
- Close the MongoDB client when the script finishes


### 🛠️ Insert and Query Product Documents

#### Description
Create product documents and save them in the `products` collection. Each product should have a name, category, price, and quantity in stock.

```python
{
    "name": "Notebook",
    "category": "stationery",
    "price": 3.5,
    "quantity": 20
}
```

#### Requirements
Completed program should:

- Insert at least three products using `insert_one()` or `insert_many()`
- Read and display all products using `find()`
- Query for products in a chosen category using a filter
- Use a comparison filter, such as finding products with a price greater than a chosen amount


### 🛠️ Update and Delete Documents

#### Description
Change product data and remove a product using specific filters. Run queries before and after each operation to confirm that the changes were applied.

#### Requirements
Completed program should:

- Update a product's quantity using `update_one()` and the `$set` operator
- Increase a product's quantity using `$inc`
- Delete one selected product using `delete_one()` and a specific filter
- Check the operation results and verify the affected product data
