# Entities

- [settings](#settings_tb)
- [setting_images](#setting_images_tb)
- [products](#products_tb)
- [product_images](#product_images_tb)
- [product_videos](#product_videos_tb)
- [categories](#categories_tb)
- [subcategories](#subcategories_tb)

# settings_tb

Has many setting_images

Name | Type
---|---
id | INT
logo | STRING
name | STRING
greeting | STRING
wait_mode | BOOLEAN
wait_interval | INT


# setting_images_tb

Belongs to one setting

Name | Type | FK Reference
---|---|---
id | INT | 
setting_id | INT | settings_tb id
filename | STRING | 
	

# products_tb

Has many product_images, product_videos

Belongs to one category and one subcategory

Name | Type | FK Reference
---|---|---
id | INT | 
category_id | INT | categories_tb id
subcategory_id | INT | subcategories_tb id
name | STRING | 
description | TEXT | 
pepper_description | TEXT | 
featured | BOOLEAN | 
ranking | INT | 
	

#product_images_tb

Belongs to one product

Name | Type | FK Reference
---|---|---
id | INT | 
product_id | INT | products_tb id
filename | STRING | 
	

#product_videos_tb

Belongs to one product

Name | Type | FK Reference
---|---|---
id | INT | 
product_id | INT | products_tb id
filename | STRING | 


# categories_tb

Has many subcategories

Name | Type
---|---
id | INT
name | STRING
	

# subcategories_tb

Belongs to one category

Name | Type | FK Reference
---|---|---
id | INT | 
category_id | INT | categories_tb id
name | STRING | 