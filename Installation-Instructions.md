Mac

Install Python 3.6
> https://www.python.org/downloads/mac-osx/

Run Python 3 virtual environment venv
> `$ python3 -m venv venv`

Start virtual environment
> `$ source venv/bin/activate`

Install requirements with pip
> `$ pip install -r requirements.txt`

Start browser application
> `$ python3 app.py`

Verify it works & then shut it down.

Check which version of Chrome you are using and download the appropriate [Chromedriver](https://chromedriver.chromium.org/downloads) in my case:
> `$ wget https://chromedriver.storage.googleapis.com/84.0.4147.30/chromedriver_mac64.zip`

Unzip & move to /usr/local/bin and make writeable:
> `$ unzip chromedriver_mac64.zip`

> `$ mv chromedriver /usr/local/bin`

> `$ chmod +x /usr/local/bin/chromedriver`

Get latest Firefox driver [geckodriver](https://github.com/mozilla/geckodriver/releases) in my case:
>  `$ wget https://github.com/mozilla/geckodriver/releases/download/v0.27.0/geckodriver-v0.27.0-macos.tar.gz`

Unzip & move to /usr bin and make writeable:
> `$ tar -xvf geckodriver-v0.27.0-macos.tar.gz`

> `$ mv geckodriver /usr/local/bin`

> `$ chmod +x /usr/local/bin/geckodriver`





