# Installation Instructions:
1.	Download The source code and the database. 
2.	For Windows users Ensure you have MySQL or XAMPP and PhpMyAdmin on your operating system, if not download them.
3.	In PhpMyAdmin create a database and name it stock, then import the database script there.
4.	Copy the source code file into the html folder or the htdocs file it will be located in the XAMPP directory.
5.	Go to **stock/index.php** and change the localhost port number to your suitable port number. See the image below
 
![](https://github.com/MBaker48/ManageIt/blob/master/Images/Images/Capture1.PNG)

6.	Go to **stock/php_action/core.php** and change the port number to your port number. See the image below.

![](https://github.com/MBaker48/ManageIt/blob/master/Images/Images/Capture2.PNG)
 
7.	From **stock/php_action/db_connect.php** ensure you have the right database name, username, and password. See the image below

![](https://github.com/MBaker48/ManageIt/blob/master/Images/Images/Capture3.PNG) 

8.	Open your favorite web browser and type in localhost:(Your port number), in my case it’s **localhost:80**
9.	You will be directed to the login page and use the following credential username “admin”, password “admin” you will be able to change them after login from the setting tap.

_Note_: To change the TAX percentage; go to **stock/orders.php** and change the TAX percentage in line 151. In my case it was 6%
		 
![](https://github.com/MBaker48/ManageIt/blob/master/Images/Images/Capture4.PNG)