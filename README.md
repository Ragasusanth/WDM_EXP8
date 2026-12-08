### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE: 30/11/2026
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```PYTHON
import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt

def convert_price_to_float(price):
    price = re.sub(r'[^\d.]', '', price)
    return float(price) if price else 0.0

def get_products(search_query):
    base_url = "https://webscraper.io/test-sites/e-commerce/static/computers/laptops?page="
    products_data = []

    for page in range(1, 6):
        response = requests.get(base_url + str(page), timeout=20)

        if response.status_code == 200:
            soup = BeautifulSoup(response.text, 'html.parser')

            products = soup.find_all('div', class_='thumbnail')

            for product in products:
                name = product.find('a', class_='title')
                price = product.find('h4', class_='price')

                if name and price:
                    title = name.get('title') or name.text.strip()

                    if search_query.lower() in title.lower():
                        products_data.append({
                            'Product': title,
                            'Price': price.text.strip()
                        })

    return sorted(products_data,
                  key=lambda x: convert_price_to_float(x['Price']))

search_query = input('Enter product to search: ')
products = get_products(search_query)

if products:

    print("\nProducts Found:", len(products))

    for product in products:
        print(product['Product'], "-", product['Price'])

    product_names = [
        product['Product'][:30] for product in products
    ]

    product_prices = [
        convert_price_to_float(product['Price'])
        for product in products
    ]

    plt.figure(figsize=(10, 6))
    plt.barh(range(len(product_prices)), product_prices,
             color='skyblue')

    plt.xlabel('Price ($)')
    plt.ylabel('Product')
    plt.title(f'Products and their Prices for {search_query.capitalize()} (Ascending Order)')
    plt.yticks(range(len(product_prices)), product_names)
    plt.gca().invert_yaxis()
    plt.tight_layout()
    plt.show()

else:
    print('No products found.')
```

### Output:
<img width="559" height="162" alt="image" src="https://github.com/user-attachments/assets/b4ef4eca-e876-4990-9e92-df53b524bf02" />
<img width="1425" height="849" alt="image" src="https://github.com/user-attachments/assets/cbd2d8ab-eae6-42b9-9b93-e086fd265c22" />


### Result:
Thus, We had Successfully implemented the Web Scraping on a E-commerce platform using (beautifulsoup) Python.
