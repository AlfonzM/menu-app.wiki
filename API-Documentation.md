# Contents
- [TL;DR](#tldr)
- [Products](#products)
- [Categories](#categories-1)
- [Subcategories](#category-subcategories)

## Note

For AJAX PUT requests, set the method to POST and add the ff line to the form:

```
<input name="_method" type="hidden" value="PUT">
```

For POST and PUT requests, refer to the [Form Field Names](https://github.com/AlfonzM/menu-app/wiki/Form-Field-Names) documentation.

## TL;DR

### Categories
- GET /categories
- GET /categories/{cat_id}
- POST /categories
- PUT /categories/{cat_id}
- DELETE /categories/{cat_id}

### Subcategories
- GET /categories/{cat_id}/subcategories
- GET /categories/{cat_id}/subcategories/{subcat_id}
- POST /categories/{cat_id}/subcategories
- PUT /categories/{cat_id}/subcategories/{subcat_id}
- DELETE /categories/{cat_id}/subcategories/{subcat_id}

### Products
- GET /products
- GET /products/{prod_id}
- POST /products
- PUT /products/{prod_id}
- DELETE /products/{prod_id}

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
  "discount": 0,
  "ranking": 0,
  "category": {
    "id": 1,
    "name": {
      "en": "Food",
      "jp": "フード",
      "cn": "餐饮"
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
    "jp": "ベーコンと卵",
    "cn": "培根和鸡蛋"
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
  "discount": 0,
  "ranking": 0,
  "category": {
    "id": 1,
    "name": {
      "en": "Food",
      "jp": "フード",
      "cn": "餐饮"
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

## Product

### GET /products/{id}

Retrieve Product object by ID

```json
{
  "id": 5,
  "category_id": 1,
  "subcategory_id": 3,
  "name": {
    "en": "Brownie a-la Mode",
    "jp": "・ラ・モードをブラウニー",
    "cn": "布朗尼一拉模式"
  },
  "description": {
    "en": "Homemade fudgy brownies with caramel sauce and vanilla ice cream",
    "jp": "キャラメルソースとバニラアイスクリームと自家製ファッジブラウニー",
    "cn": "自制软糖巧克力蛋糕与焦糖酱和香草冰淇淋"
  },
  "pepper_description": {
    "en": "Homemade fudgy brownies with caramel sauce and vanilla ice cream",
    "jp": "キャラメルソースとバニラアイスクリームと自家製ファッジブラウニー",
    "cn": "自制软糖巧克力蛋糕与焦糖酱和香草冰淇淋"
  },
  "featured": 0,
  "discount": 0,
  "ranking": 0,
  "category": {
    "id": 1,
    "name": {
      "en": "Food",
      "jp": "フード",
      "cn": "餐饮"
    }
  },
  "subcategory": {
    "id": 3,
    "category_id": 1,
    "name": "Dessert"
  },
  "images": [],
  "videos": []
}
```

## Categories

### GET /categories

Returns array of Category objects

__Sample response:__

```json
[
  {
    "id": 1,
    "name": {
      "en": "Food",
      "jp": "フード",
      "cn": "餐饮"
    }
  },
  {
    "id": 2,
    "name": {
      "en": "Books",
      "jp": "図書",
      "cn": "图书"
    }
  }
]
```

### GET /categories/{category_id}

Returns array of Category objects with subcategories

__Sample response:__

```json
{
  "id": 1,
  "name": {
    "en": "Food",
    "jp": "フード",
    "cn": "餐饮"
  },
  "subcategories": [
    {
      "id": 1,
      "category_id": 1,
      "name": {
        "en": "Breakfast",
        "jp": "朝ごはん",
        "cn": "早餐"
      }
    },
    {
      "id": 2,
      "category_id": 1,
      "name": {
        "en": "Lunch",
        "jp": "ランチ",
        "cn": "午餐"
      }
    },
    {
      "id": 3,
      "category_id": 1,
      "name": {
        "en": "Dessert",
        "jp": "ディナー",
        "cn": "晚餐"
      }
    }
  ]
}
```

## Category Subcategories

### GET /categories/{id}/subcategories

Returns array of Subcategory objects of given Category id

__Sample response:__

```json
[
  {
    "id": 1,
    "category_id": 1,
    "name": {
      "en": "Breakfast",
      "jp": "朝ごはん",
      "cn": "早餐"
    }
  },
  {
    "id": 2,
    "category_id": 1,
    "name": {
      "en": "Lunch",
      "jp": "ランチ",
      "cn": "午餐"
    }
  },
  {
    "id": 3,
    "category_id": 1,
    "name": {
      "en": "Dessert",
      "jp": "ディナー",
      "cn": "晚餐"
    }
  }
]
```