# Data
 
The raw data is not stored in this repository. It is the public **Brazilian E-Commerce Public Dataset by Olist**, published on Kaggle (search for "Brazilian E-Commerce Public Dataset by Olist").
 
Download the zip file and extract the CSV files below. The payments file comes with the download but is not used.
 
| File | Content |
|---|---|
| `olist_orders_dataset.csv` | Orders, status and timestamps (approval, carrier, delivery, estimated delivery) |
| `olist_order_items_dataset.csv` | Items per order, price, freight, seller |
| `olist_order_reviews_dataset.csv` | Review scores and timestamps |
| `olist_customers_dataset.csv` | Customer location (ZIP prefix, city, state) |
| `olist_sellers_dataset.csv` | Seller location |
| `olist_products_dataset.csv` | Product attributes |
| `product_category_name_translation.csv` | Category names in English |
| `olist_geolocation_dataset.csv` | Coordinates by ZIP prefix |
 
Place the files in the folder the notebooks read from (see the main README): `MyDrive/olist` in Colab, or the folder named in the `OLIST_DIR` environment variable when running locally. The notebooks find files by name, so a prefix added by a download is fine.
 
