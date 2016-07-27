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
    "id": 1,
    "category_id": 1,
    "subcategory_id": 3,
    "name": {
      "en": "Ice cream",
      "jp": "アイスクリーム",
      "ch": "冰淇淋"
    },
    "description": {
      "en": "Vanilla",
      "jp": "バニラ",
      "cn": "香草"
    },
    "pepper_description": {
      "en": "Buy our Vanilla flavored ice cream its the best yey",
      "jp": "私たちのバニラ味のアイスクリームにその最高のを買います",
      "cn": "购买我们的香草味冰淇淋的最佳"
    },
    "featured": 0,
    "ranking": 0,
    "category": {
      "id": 1,
      "name": {
        "en": "Food",
        "jp": "Jap Food"
      }
    },
    "subcategory": {
      "id": 3,
      "category_id": 1,
      "name": "Dessert"
    },
    "images": [
      {
        "id": 1,
        "product_id": 1,
        "filename": "icecream1.jpg"
      },
      {
        "id": 2,
        "product_id": 1,
        "filename": "icecream2.jpg"
      },
      {
        "id": 3,
        "product_id": 1,
        "filename": "icecream3.jpg"
      }
    ],
    "videos": []
  },
  {
    "id": 2,
    "category_id": 1,
    "subcategory_id": 1,
    "name": {
      "en": "Bacon and egg",
      "jp": "ベーコンと卵"
    },
    "description": {
      "en": "Bacon and egg meal",
      "jp": "ベーコンと卵の食事",
      "cn": "培根和鸡蛋饭"
    },
    "pepper_description": {
      "en": "With free unlimited coffee yey",
      "jp": "無制限の無料のコーヒーYEYと",
      "cn": "随着自由无限的咖啡"
    },
    "featured": 0,
    "ranking": 0,
    "category": {
      "id": 1,
      "name": {
        "en": "Food",
        "jp": "Jap Food"
      }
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
  "name": {
    "en": "Bacon and egg",
    "jp": "ベーコンと卵"
  },
  "description": {
    "en": "Bacon and egg meal",
    "jp": "ベーコンと卵の食事",
    "cn": "培根和鸡蛋饭"
  },
  "pepper_description": {
    "en": "With free unlimited coffee yey",
    "jp": "無制限の無料のコーヒーYEYと",
    "cn": "随着自由无限的咖啡"
  },
  "featured": 0,
  "ranking": 0,
  "category": {
    "id": 1,
    "name": {
      "en": "Food",
      "jp": "Jap Food"
    }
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