# Contents
- [Products](#products)
- [Categories](#categories)
- [Subcategories](#subcategories)

## Products

### GET /products

Returns array of Product objects

__URL Parameters:__

URL|Description
---|---
cat | Filter by category ID
subcat | Filter by subcategory ID
name | Filter by name
featured | Featured products only
sort | Sort by "name", "created_at", or "ranking"
sort_type | desc or asc order

Ex: /products?cat=2&name=chairs&sort=ranking&sort_type=asc

__Sample response:__

```json
[
  {
    "id": 2,
    "category_id": 1,
    "subcategory_id": 1,
    "name": "Bacon and egg",
    "description": "Bacon and egg meal",
    "pepper_description": "With free unlimited coffee yey",
    "featured": 0,
    "ranking": 0,
    "category": {
      "id": 1,
      "name": "Food"
    },
    "subcategory": {
      "id": 1,
      "category_id": 1,
      "name": "Breakfast"
    },
    "images": [
      {
        "id": 4,
        "product_id": 2,
        "filename": "baconandeggs1.jpg"
      },
      {
        "id": 5,
        "product_id": 2,
        "filename": "baconandeggs2.jpg"
      }
    ],
    "videos": [
      {
        "id": 1,
        "product_id": 2,
        "filename": "baconeggvideo.mp4"
      }
    ]
  }
]
```

## Product

### GET /products/{id}

Retrieve Product object by ID

```json
{
  "id": 2,
  "category_id": 1,
  "subcategory_id": 1,
  "name": "Bacon and egg",
  "description": "Bacon and egg meal",
  "pepper_description": "With free unlimited coffee yey",
  "featured": 0,
  "ranking": 0,
  "category": {
    "id": 1,
    "name": "Food"
  },
  "subcategory": {
    "id": 1,
    "category_id": 1,
    "name": "Breakfast"
  },
  "images": [
    {
      "id": 4,
      "product_id": 2,
      "filename": "baconandeggs1.jpg"
    }
  ],
  "videos": [
    {
      "id": 1,
      "product_id": 2,
      "filename": "baconeggvideo.mp4"
    }
  ]
}
```

## Categories

### GET /categories

Returns array of Category objects with subcategories

__Sample response:__

```json
[
  {
    "id": 1,
    "name": "Food",
    "subcategories": [
      {
        "id": 1,
        "category_id": 1,
        "name": "Breakfast"
      },
      {
        "id": 2,
        "category_id": 1,
        "name": "Lunch"
      },
      {
        "id": 3,
        "category_id": 1,
        "name": "Dessert"
      }
    ]
  },
  {
    "id": 2,
    "name": "Books",
    "subcategories": [
      {
        "id": 4,
        "category_id": 2,
        "name": "Fiction"
      },
      {
        "id": 5,
        "category_id": 2,
        "name": "Non-Fiction"
      },
      {
        "id": 6,
        "category_id": 2,
        "name": "Sci-fi"
      }
    ]
  }
]
```

## Subcategories

### GET /categories/{id}/subcategories

Returns array of Subcategory objects of given Category id

__Sample response:__

```json
[
  {
    "id": 1,
    "category_id": 1,
    "name": "Breakfast"
  },
  {
    "id": 2,
    "category_id": 1,
    "name": "Lunch"
  },
  {
    "id": 3,
    "category_id": 1,
    "name": "Dessert"
  }
]
```