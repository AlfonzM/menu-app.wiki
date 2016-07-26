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