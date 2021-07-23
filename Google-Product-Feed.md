### Install Amasty Product Feed Module
php74 -dmemory_limit=5G /usr/local/bin/composer.phar require amasty/feed:2.6.11
### Setup Google Merchant Account
* Create Google Merchant account
* Verify and claim website
https://support.google.com/merchants/answer/176793

![Claim website](https://user-images.githubusercontent.com/4607382/126584912-a269939a-946f-462f-88a2-4f98d8e16588.png)


**Notes:**
**You can only have one website per Merchant Center account. Have more than one website? Set up an advanced account**. https://support.google.com/merchants/answer/188487
### Setup Product Feed
Product -> Setup multiple products -> See all methods -> Select type Upload (using SFTP) 

![](https://user-images.githubusercontent.com/4607382/126585054-bdb900d8-aea0-48bb-b745-25e7ef443b2b.png)


![](https://user-images.githubusercontent.com/4607382/126585073-c4144742-6866-4961-9edd-21890d1fb459.png)

![](https://user-images.githubusercontent.com/4607382/126585082-6061c42b-18e8-46f1-b4c3-f99b0d506349.png)

with Feed settings, set file name same as the output File Name in Profile from Magento.

refer https://amasty.com/docs/doku.php?id=magento_2:product_feed to setup profile in Magento

### setup SFTP
get SFTP info

![](https://user-images.githubusercontent.com/4607382/126735712-c959b4c5-037e-48dc-977c-e6cb6bf6ad82.png)

Result 

![](https://user-images.githubusercontent.com/4607382/126735479-8e5344e6-dfb5-4852-b01c-bf9b4d855387.png)

