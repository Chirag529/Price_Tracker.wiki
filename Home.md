# Code Documentation
#  Price Notifier

## Introduction

This script checks the price of a product (In this Case iPhone 13) on [Flipkart](https://www.flipkart.com) and sends an email notification if the price drops below a certain threshold. The script uses Chrome WebDriver to capture a screenshot of the product webpage and sends the screenshot as an email attachment.

## Prerequisites

To run this script, you need to have the following packages installed:

`os`: Provides functions to interact with the operating system, such as accessing environment variables and file operations.<br />
`requests`: Enables making HTTP requests to fetch data from websites and APIs easily. <br />
`beautifulsoup4`: Parses HTML and XML documents, making it easy to extract data from web pages.<br />
`smtplib`: Allows sending emails using the Simple Mail Transfer Protocol (SMTP).<br />
`urllib3`: Provides a high-level interface for making HTTP requests with advanced features and connection pooling.<br />
`dotenv`: Loads environment variables from a .env file into the os.environ dictionary.<br />
`selenium`: Automates web browsers, enabling tasks like web scraping, testing, and browser automation.<br />
`email`: Provides classes and modules for creating, sending, and managing email messages.<br />
`schedule`: Allows scheduling recurring tasks at specific times or intervals.<br />
`time`: Provides various time-related functions and utilities, including sleeping and measuring time intervals.<br />
`warnings`: Controls the behavior of warning messages in Python, including filtering, suppression, and configuration.<br />

You also need to have the Chrome WebDriver installed and configured correctly.

## Configuration

Before running the script, you need to set up some configuration:

### Environment Variables

The script retrieves the email and password from environment variables. You need to set the following environment variables in .env file:

- `EMAIL` - your email address
- `PASSWORD` - your email password

### Product URL

The script checks the price of a specific product on Flipkart. You need to set the `product_url` variable to the URL of the product page.

### Recipient's Email Address

The script sends the notification email to a list of recipients. You need to set the `recipient` variable to a list of email addresses.

### Scheduled Task

The script is set to run as a scheduled task daily at a specific time (10:00 AM). You can change the scheduled time by modifying the `check_and_notify_if_price_dropped` function and the `schedule.every().day.at("10:00")` line.

Additionally, you can also modify the sleep time between each scheduled task by changing the `time.sleep(1)` line.

## Usage

To use the script, follow these steps:

1. Set up the configuration as described above.
2. Run the script.
3. The script will run as a scheduled task and check the price daily.
4. If the price drops below the threshold, the script will send an email notification to the recipients.

## Script Explanation

### Importing Required Libraries

```python
import os
import requests
from bs4 import BeautifulSoup
import smtplib
import urllib3
from dotenv import load_dotenv
from selenium import webdriver
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.mime.image import MIMEImage
import schedule
import time
import warnings
```

This code block imports the required libraries for the script.

### Loading Environment Variables

```python
load_dotenv()
```

This code block loads the environment variables from the `.env` file.

### Disabling SSL Warnings

```python
urllib3.disable_warnings()
```

This code block disables SSL warnings from urllib3.

### Retrieving Email and Password

```python
email = os.getenv("EMAIL")
password = os.getenv("PASSWORD")
```

This code block retrieves the email and password from the environment variables.

### Setting up the Chrome WebDriver

```python
options = webdriver.ChromeOptions()
options.add_argument("--headless")
options.add_experimental_option('excludeSwitches', ['enable-logging'])
driver = webdriver.Chrome(options=options)
```

This code block sets up the Chrome WebDriver with headless mode (without GUI) and ignores the warning.

### Reading and Updating the Last Known Price

```python
def get_last_known_price():
    try:
        with open("last_known_price.txt", "r") as f:
            return float(f.read().strip())
    except FileNotFoundError:
        return 0.0

def update_last_known_price(price):
    with open("last_known_price.txt", "w") as f:
        f.write(str(price))
```

These code blocks define functions to read and update the last known price from the "last_known_price.txt" file.

### Checking Price and Sending Email

```python
def check_price_and_send_email():
    product_url = 'https://www.flipkart.com/apple-iphone-13-starlight-128-gb/p/itmc9604f122ae7f?pid=MOBG6VF5ADKHKXFX&lid=LSTMOBG6VF5ADKHKXFXQGX7PK&marketplace=FLIPKART&q=iphone&store=tyy%2F4io&spotlightTagId=BestsellerId_tyy%2F4io&srno=s_1_1&otracker=search&otracker1=search&fm=Search&iid=821753ca-4b19-4889-bb79-c3c5f197b93a.MOBG6VF5ADKHKXFX.SEARCH&ppt=sp&ppn=sp&ssid=ioo97iq8280000001691306394953&qH=0b3f45b266a97d70'
    re = requests.get(product_url, verify=False)
    res = re.content
    soup = BeautifulSoup(res, 'html.parser')
    price_str = soup.find('div', attrs={'class': '_30jeq3 _16Jk6d'}).text[1:]
    price_str = price_str.replace(',', '')
    price = float(price_str)

    if price < 60000:
        driver.get(product_url)
        driver.save_screenshot("product_screenshot.png")
        driver.quit()

        # Set up SMTP server and login with sender's credentials
        smt = smtplib.SMTP('smtp.gmail.com', 587)        # Setup SMTP server       
        smt.ehlo()                                       # Initialize SMTP server
        smt.starttls()                                   # Start TLS encryption
        smt.login(email, password)                       # Login with Sender's credentials

        # Define recipient's email address
        recipient = ['Receipt_1','Receipt_2', ...]

        subject = "Price Notifier"
        body = f"Hi, price has dropped to {price}. Go buy it now!\n\nProduct URL: <a href='{product_url}'>Visit Website</a>"

        msg = MIMEMultipart()
        msg["From"] = email
        msg["To"] = recipient
        msg["Subject"] = subject

        msg.attach(MIMEText(body, "plain"))

        with open("product_screenshot.png", "rb") as f:
            image_data = f.read()
            image_part = MIMEImage(image_data, name="product_screenshot.png")
            image_part.add_header("Content-Disposition", "attachment", filename="product_screenshot.png")
            msg.attach(image_part)

        smt.send_message(msg)

        smt.quit()

        update_last_known_price(price)

        return price
    else:
        return 0
```

This code block defines a function to check the price of the product on Flipkart, capture a screenshot of the product webpage, and send an email notification if the price drops below 60,000 Indian Rupees.

### Checking and Notifying if Price Dropped

```python
def check_and_notify_if_price_dropped():
    last_known_price = get_last_known_price()
    current_price = check_price_and_send_email()

    if current_price < last_known_price:
        print(f"Price has dropped from {last_known_price} to {current_price}.")
    elif current_price == 0:
        print("Error occurred while fetching the price.")
    else:
        print("Price has not dropped.")
```

This code block defines a function to check if the price has dropped and notify the user. It compares the current price with the last known price.

### Scheduling the Task

```python
schedule.every().day.at("10:00").do(check_and_notify_if_price_dropped)

while True:
    schedule.run_pending()
    time.sleep(1)
```

This code block schedules the task to run daily at 10:00 AM and runs the scheduled tasks in an infinite loop.

## Conclusion

This script allows you to automatically check the price of a product on Flipkart and receive email notifications if the price drops below a certain threshold. It shows how to use Chrome WebDriver, send email using SMTP, and schedule tasks using the `schedule` library.