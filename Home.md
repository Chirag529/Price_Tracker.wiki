# Code Documentation

## Introduction
This code is designed to check the price of a product on the Flipkart website and send a notification via email if the price drops below a certain threshold. The code runs continuously using a while loop and checks the price once a day.

## Libraries Used
- os: provides a way to interact with operating system functionality, in this case, to access environment variables.
- requests: allows sending HTTP requests and retrieving the response data.
- BeautifulSoup: a library for parsing HTML and XML documents.
- smtplib: provides an interface to send email messages.
- time: provides various time-related functions, including pausing the execution of the code.
- urllib3: a library for making HTTP requests.

## Code Explanation
1. The code begins by importing the necessary libraries and modules.

```python
import os
import requests
from bs4 import BeautifulSoup
import smtplib
import time
import urllib3
from dotenv import load_dotenv
```

2. The `load_dotenv()` function is used to load environment variables from a .env file.

```python
load_dotenv()
```

3. The `urllib3.disable_warnings()` function is called to disable SSL warnings.

```python
urllib3.disable_warnings()
```

4. The code enters a while loop to ensure that it runs continuously.

```python
while True:
```

5. Inside the while loop, a GET request is made to the Flipkart website using the `requests.get()` function. The URL provided is for an iPhone 13 product page.

```python
re = requests.get('https://www.flipkart.com/apple-iphone-13-starlight-128-gb/p/itmc9604f122ae7f?pid=MOBG6VF5ADKHKXFX&lid=LSTMOBG6VF5ADKHKXFXQGX7PK&marketplace=FLIPKART&q=iphone&store=tyy%2F4io&spotlightTagId=BestsellerId_tyy%2F4io&srno=s_1_1&otracker=search&otracker1=search&fm=Search&iid=821753ca-4b19-4889-bb79-c3c5f197b93a.MOBG6VF5ADKHKXFX.SEARCH&ppt=sp&ppn=sp&ssid=ioo97iq8280000001691306394953&qH=0b3f45b266a97d70', verify=False)
```

6. The response content is stored in the `res` variable.

```python
res = re.content
```

7. The BeautifulSoup library is used to parse the HTML content of the response.

```python
soup = BeautifulSoup(res, 'html.parser')
```

8. The code finds the HTML element containing the price information and extracts the text. The price is then converted from a string to a float.

```python
price_str = soup.find('div', attrs={'class': '_30jeq3 _16Jk6d'}).text[1:]
price_str = price_str.replace(',', '')
price = float(price_str)
```

9. The code checks if the price is less than a specified amount (in this case, 60,000). If the condition is met, an email notification is sent.

```python
if price < 60000:
    email = os.getenv("EMAIL")
    password = os.getenv("PASSWORD")

    smt = smtplib.SMTP('smtp.gmail.com', 587)
    smt.ehlo()
    smt.starttls()
    smt.login(email, password)

    recipients = ['chiragtiwari778@gmail.com']
    smt.sendmail(email, recipients,
                f"Subject: Headphones Price Notifier\n\nHi, price has dropped to {price}. Go buy it now!")

    smt.quit()
```

10. The code pauses for 24 hours using the `time.sleep()` function before checking the price again.

```python
time.sleep(24*60*60)
```

This process continues indefinitely until the code is stopped manually.