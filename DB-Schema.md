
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

Belgons to one setting

Name | Type
---|---
id | INT
setting_id | INT
filename | STRING
	

# products_tb

Has many product_images, product_videos

Has one category, subcategory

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
	

#product_images_tb

Belongs to one product

Name | Type
---|---
id | INT
product_id | INT
filename | STRING
	

#product_videos_tb

Belongs to one product

Name | Type
---|---
id | INT
product_id | INT
filename | STRING


# categories_tb

Belongs to one product

Name | Type
---|---
id | INT
name | STRING
	

# subcategories_tb

Belongs to one category, product

Name | Type
---|---
id | INT
category_id | INT
name | STRING