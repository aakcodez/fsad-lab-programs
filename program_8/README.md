# Program 8: MongoDB Aggregation Pipeline & Text Search

Execute an aggregation pipeline and its operations to illustrate **text search** on a `catalog` data collection.

---

## Aim
To create a `catalog` collection in MongoDB, build a compound **text index** on `name`, `description`, and `tags`, and execute an aggregation pipeline using `$match` (`$text`) and `$project` (`$meta: "textScore"`).

# Program 8: MongoDB Aggregation Pipeline & Text Search

Execute an aggregation pipeline and its operations to illustrate **text search** on a `catalog` data collection.

---

## Aim
To create a `catalog` collection in MongoDB, build a compound **text index** on `name`, `description`, and `tags`, and execute an aggregation pipeline using `$match` (`$text`) and `$project` (`$meta: "textScore"`).

## Software Required
- MongoDB Server & MongoDB Shell (`mongosh`)
- VS Code / Ubuntu Terminal

---

## Execution Command

```bash
cd program_8
mongosh < queries.js


Step 1: Create queries.jsNavigate into program_8 and write the complete queries.js file:Bashcd ~/Documents/3rd\ sem/FSAD/fsad-lab-programs/program_8

cat << 'EOF' > queries.js
// Reset collection so re-running the script doesn't create duplicates
db.catalog.drop();

// Step 1: Prepare sample catalog collection
db.catalog.insertMany([
  {
    item_id: "A001",
    name: "Classic Leather Backpack",
    description: "Durable leather backpack with multiple compartments, perfect for daily commute or light travel.",
    tags: ["leather", "backpack", "travel", "work"],
    price: 120.00,
    in_stock: true
  },
  {
    item_id: "A002",
    name: "Ergonomic Office Chair",
    description: "Adjustable office chair with lumbar support and breathable mesh, ideal for long working hours.",
    tags: ["office", "chair", "ergonomic", "comfort"],
    price: 280.00,
    in_stock: false
  },
  {
    item_id: "A003",
    name: "Durable Cotton T-Shirt",
    description: "A soft and durable t-shirt made from 100% organic cotton. Eco-friendly and comfortable.",
    tags: ["cotton", "tshirt", "organic", "eco-friendly"],
    price: 25.00,
    in_stock: true
  }
]);

// Step 2: Create a text index on name, description, and tags
db.catalog.createIndex({
  name: "text",
  description: "text",
  tags: "text"
});

// Step 3: Build and execute the aggregation pipeline
print("\n--- Text Search Aggregation Results for 'durable backpack' ---");
printjson(
  db.catalog.aggregate([
    // Stage 1: Filter documents using the text index
    {
      $match: {
        $text: {
          $search: "durable backpack"
        }
      }
    },
    // Stage 2: Reshape output and include the relevance score
    {
      $project: {
        _id: 0,
        name: 1,
        price: 1,
        score: { $meta: "textScore" }
      }
    }
  ]).toArray()
);
EOF
Step 2: Run the Script in mongoshMake sure MongoDB is running, then execute:Bashmongosh < queries.js
Expected Output:[
  {
    "name": "Classic Leather Backpack",
    "price": 120,
    "score": 1.5
  },
  {
    "name": "Durable Cotton T-Shirt",
    "price": 25,
    "score": 0.75
  }
]
```[cite: 27]



##OR


Step 1: Prepare Sample catalog Collection   JavaScriptdb.catalog.insertMany([
  {
    item_id: "A001",
    name: "Classic Leather Backpack",
    description: "Durable leather backpack with multiple compartments, perfect for daily commute or light travel.",
    tags: ["leather", "backpack", "travel", "work"],
    price: 120.00,
    in_stock: true
  },
  {
    item_id: "A002",
    name: "Ergonomic Office Chair",
    description: "Adjustable office chair with lumbar support and breathable mesh, ideal for long working hours.",
    tags: ["office", "chair", "ergonomic", "comfort"],
    price: 280.00,
    in_stock: false
  },
  {
    item_id: "A003",
    name: "Durable Cotton T-Shirt",
    description: "A soft and durable t-shirt made from 100% organic cotton. Eco-friendly and comfortable.",
    tags: ["cotton", "tshirt", "organic", "eco-friendly"],
    price: 25.00,
    in_stock: true
  }
]);

Step 2: Create a Text Index
JavaScript
db.catalog.createIndex({
  name: "text",
  description: "text",
  tags: "text"
});
Note: A MongoDB collection can have at most one text index.

Step 3: Aggregation Pipeline
JavaScript
db.catalog.aggregate([
  // Stage 1: Filter documents using the text index
  {
    $match: {
      $text: {$search: "durable backpack"
      }
    }
  },
  // Stage 2: Reshape output and include the relevance score
  {
    $project: {
      _id: 0,
      name: 1,
      price: 1,
      score: { $meta: "textScore" }
    }
  }
]);

Step 4: Expected Output
[
  {
    "name": "Classic Leather Backpack",
    "price": 120,
    "score": 1.5
  },
  {
    "name": "Durable Cotton T-Shirt",
    "price": 25,
    "score": 0.75
  }
]
