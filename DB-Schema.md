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

[Back to top](#entities)

# setting_images_tb

Belongs to one setting

Name | Type
---|---
id | INT
setting_id | INT
filename | STRING
	
[Back to top](#entities)

# products_tb

Has many product_images, product_videos

Belongs to one category and one subcategory

Name | Type
---|---
id | INT
category_id | INT
subcategory_id | INT | foreign key: categories_tb
name | STRING
description | TEXT
pepper_description | TEXT
featured | BOOLEAN
ranking | INT
	
[Back to top](#entities)

#product_images_tb

Belongs to one product

Name | Type
---|---
id | INT
product_id | INT
filename | STRING
	
[Back to top](#entities)

#product_videos_tb

Belongs to one product

Name | Type
---|---
id | INT
product_id | INT
filename | STRING

[Back to top](#entities)

# categories_tb

Name | Type
---|---
id | INT
name | STRING
	
[Back to top](#entities)

# subcategories_tb

Belongs to one category

Name | Type
---|---
id | INT
category_id | INT
name | STRING

[Back to top](#entities)