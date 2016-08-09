# Contents
- [Overview](#overview)
- [Settings](#settings-1)
- [Products](#products-1)
- [Categories](#categories-1)
- [Subcategories](#category-subcategories)

## Notes

1. For AJAX PUT requests, set the method to POST and add the ff line to the form:

    ```html
    <input name="_method" type="hidden" value="PUT">
    ```

2. For POST and PUT requests, refer to the [Form Field Names](https://github.com/AlfonzM/menu-app/wiki/Form-Field-Names) documentation.

3. All successful POST and PUT requests will return the newly created/edited object. i.e. POST /products will return a Product object

## Overview

### Base URL: http://mysite.com/api/v1/{route}

### Settings
- GET /settings
- GET /settings/{setting_id}
- POST /settings
- PUT /settings/{setting_id}
- DELETE /settings/{setting_id}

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

## Settings

### GET /settings

Returns array of Setting objects

__Sample response:__

```json
[
  {
    "id": 1,
    "logo": "http://localhost:8000/files/awesome-logo.png",
    "name": "Awesome",
    "greeting": {
      "en": "Hello, welcome to Awesome!",
      "jp": "こんにちは、恐ろしいへようこそ！",
      "cn": "您好，欢迎您真棒！"
    },
    "default_language": "en",
    "languages": "en,jp,cn",
    "wait_mode": 1,
    "wait_interval": 60,
    "images": [
      {
        "id": 1,
        "setting_id": 1,
        "filename": "http://localhost:8000/files/awesome-slideshow-1.png"
      },
      {
        "id": 2,
        "setting_id": 1,
        "filename": "http://localhost:8000/files/awesome-slideshow-2.png"
      }
    ]
  }
]
```

### GET /settings/{id}

Return Setting object by ID

__Sample response:__

```json
{
  "id": 1,
  "logo": "http://localhost:8000/files/awesome-logo.png",
  "name": "Awesome",
  "greeting": {
    "en": "Hello, welcome to Awesome!",
    "jp": "こんにちは、恐ろしいへようこそ！",
    "cn": "您好，欢迎您真棒！"
  },
  "default_language": "en",
  "languages": "en,jp,cn",
  "wait_mode": 1,
  "wait_interval": 60,
  "images": [
    {
      "id": 1,
      "setting_id": 1,
      "filename": "http://localhost:8000/files/awesome-slideshow-1.png"
    },
    {
      "id": 2,
      "setting_id": 1,
      "filename": "http://localhost:8000/files/awesome-slideshow-2.png"
    }
  ]
}
```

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
    "discount": null,
    "ranking": null,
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
      "name": {
        "en": "Dessert",
        "jp": "ディナー",
        "cn": "晚餐"
      }
    },
    "images": [
      {
        "id": 1,
        "product_id": 1,
        "filename": "http://morellisicecream.com/wp-content/uploads/2014/05/MIC-3scoops-banner.png"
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
    "discount": null,
    "ranking": null,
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
      "name": {
        "en": "Breakfast",
        "jp": "朝ごはん",
        "cn": "早餐"
      }
    },
    "images": [
      {
        "id": 2,
        "product_id": 2,
        "filename": "http://www.lowcarbdietworks.com/members/recipes/wp-content/uploads/2011/01/bacon-eggs.jpg"
      }
    ],
    "videos": []
  },
]
```

## Product

### GET /products/{id}

Retrieve Product object by ID

__Sample response:__

```json
{
  "id": 5,
  "category_id": 1,
  "subcategory_id": null,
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
  "discount": null,
  "ranking": null,
  "category": {
    "id": 1,
    "name": {
      "en": "Food",
      "jp": "フード",
      "cn": "餐饮"
    }
  },
  "subcategory": null,
  "images": [
    {
      "id": 5,
      "product_id": 5,
      "filename": "https://www.bigelowtea.com/getattachment/09250cf9-7f79-4da1-9a78-6c0a6c17ab26/Chocolate-Mint-Brownies-a-la-Mode"
    }
  ],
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