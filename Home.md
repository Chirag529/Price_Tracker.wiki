# Code Documentation

The following code fetches the price of iPhone 13 from the Flipkart website and sends an email notification if the price drops below a certain value. The code runs continuously, checking the price once a day.

## Required Libraries

The code requires the following libraries to be imported:

- requests: for sending HTTP requests to the Flipkart website.
- bs4 (BeautifulSoup): for parsing the HTML content of the website.
- smtplib: for setting up an SMTP connection to send email notifications.
- time: for introducing a delay in the code execution.
- urllib3: for disabling SSL certificate verification.

```python
import requests
from bs4 import BeautifulSoup
import smtplib
import time
import urllib3
```

## Disable SSL Certificate Verification

SSL certificate verification is disabled using the `urllib3.disable_warnings()` function.

```python
urllib3.disable_warnings()
```

## Continuous Execution

The code uses a `while` loop to ensure continuous execution, checking the price once a day.

```python
while True:
    # Code logic goes here
    time.sleep(24*60*60)
```

## Fetching HTML Content

The code sends a GET request to the Flipkart page to fetch the HTML content of the product page using the `requests.get()` method.

```python
re = requests.get('https://www.flipkart.com/apple-iphone-13-starlight-128-gb/p/itmc9604f122ae7f?pid=MOBG6VF5ADKHKXFX&lid=LSTMOBG6VF5ADKHKXFXQGX7PK&marketplace=FLIPKART&q=iphone&store=tyy%2F4io&spotlightTagId=BestsellerId_tyy%2F4io&srno=s_1_1&otracker=search&otracker1=search&fm=Search&iid=821753ca-4b19-4889-bb79-c3c5f197b93a.MOBG6VF5ADKHKXFX.SEARCH&ppt=sp&ppn=sp&ssid=ioo97iq8280000001691306394953&qH=0b3f45b266a97d70', verify=False)
```
## Extract the content from the response object
```python
res = response.content
```

## Parsing HTML Content

The fetched HTML content is then parsed using the BeautifulSoup library.

```python
soup = BeautifulSoup(res, 'html.parser')
```

## Extracting Price

The price of the iPhone is extracted from the parsed HTML content by finding the appropriate element with the help of CSS selectors. This element is found using the `soup.find()` method and its corresponding CSS selector.

```python
price_str = soup.find('div', attrs={'class': '_30jeq3 _16Jk6d'}).text[1:]
```

## Modifying Price String

The extracted price is stored as a string. To convert it to a numeric value (float), the string is modified by removing comma separators (if any) and converting the modified string to a float.

```python
price_str = price_str.replace(',', '')
price = float(price_str)
```

## Sending Email Notification

If the price is found to be less than the desired value (in this case, less than 60000), an email notification is sent to a list of recipients.

```python
if price < 60000:
    # Code for sending email notification goes here
```

### Setting up SMTP Connection

First, an SMTP object is created and a connection is established with the SMTP server of the email provider.

```python
smt = smtplib.SMTP('smtp.gmail.com', 587)
smt.ehlo()
smt.starttls()
```

### Logging in to Gmail Account

The sender's email account details are used to login to the Gmail account.

```python
smt.login('User_ID', 'User_Password')
```

### Setting Recipients

A list of recipients is created with the required email addresses.

```python
recipients = ['Receiver_ID_1', 'Receiver_ID_2', ...]
```

### Sending Email

The email notification is sent using the `smt.sendmail()` method. The subject and body of the email are specified in the message argument.

```python
smt.sendmail('Sender_Id', recipients, f"Subject: iPhone Price Notifier\n\nHi, price has dropped to {price}. Go buy it now!!!")
```

### Closing SMTP Connection

Once the email has been sent, the SMTP connection is terminated.

```python
smt.quit()
```

## Delaying Execution

After sending the email notification (if applicable), the code waits for 24 hours before checking the price again. This is achieved using the `time.sleep()` method, which suspends the code execution for the specified number of seconds.

```python
time.sleep(24*60*60)
```

Note: It is important to provide actual email addresses and passwords in the code to send email notifications successfully.