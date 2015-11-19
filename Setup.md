#Setup Instructions
Here we will walk you through setting up the application, configuring mySQL, Sendgrid & Twilio and setting a cronjob.
<p>*To use this application, you must have a linux server with php5 installed*
#The Basics
<p>1.  `git clone https://github.com/johnathanmartin/hhslunchbalance`
<p>2. Edit `config.php` file & replace `$schoolusername = "username";` & `$schoolpassword = "password";` with your own credentials. 
<p>3. Run a test by using `php gencookie.php` then run `php start.php`
#Setting up eMail Notifications
<p>1. Create a free account at [Sendgrid](http://sendgrid.com)
<p>2. Edit `config.php` file and change `$sgactive = "false";` to `$sgactive = "true";`. Then replace the following variables with your sendgrid credentials.
<p>
`//Sendgrid`
<br>
`$sgactive = "true";`
<br>
`$apiuser = "sendgridusername";`
<br>
`$apipass = "sendgridpassword";`
<br>
`$emailto = "notificationemail@domain.com";`
<br>
`$emailfrom = "sender@yourdomain.com";`
<p>3. Test settings by running `php gencookie.php` and `php start.php`
#Setting up SMS 
<p>*Twilio is a paid messaging service! $1.00 per Month + $0.0075 notification*
<br>*If you do not plan on using Twilio you may skip this step*
<p>1. Signup for an account at [Twilio.com](https://www.twilio.com/)
<p>Edit `config.php` file to match your Twilio account settings and change `$twilioactive = "false";` to `$twilioactive = "true";`
<p>
`//Twilio`
<br>
`$twilioactive = "true";`
<br>
`$AccountSid = "ACXXXXXXXXXXXXXXXXXXXXXXXXXXXXX";` Available at Account Settings on Twilio 
<br>
`$AuthToken = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX";` Available at Account Settings on Twilio 
<br>
`$fromnumber = "12625555555";` Available at Phone Numbers on Twilio<br>
`$people = array(`
<br>
`	"12625551234" => "YourName",` The phone number where you wish to receive notifications
<br>
`);`

#Setting up MySQL
<p>*If you do not plan on using mySQL you may skip this step*
<p>1. Import hhs.sql file to database
<p>2. Edit `config.php` file in `hhslunchbalance/` to match your database settings and change `$dbactive = "false"` to `$dbactive = "true"`. 

`//Database`
<br>
`$dbactive = "true";`
<br>
`$server = "localhost";`
<br>
`$dbuser = "root";`
<br>
`$dbpass = "password";`
<br>
`$dbname = "hhs";`

#Create Notification Schedule
*To have the application run you must setup the task using crontab*
<p>
Run `crontab -e`
<p>
Place the following at the end of the file, replacing `fulldirectorypath` as the directory where hhslunchbalance is located
<p>

 `30 12 * * 1-5 php /fulldirectorypath/hhslunchbalance/gencookie.php` 
<br>
 `40 12 * * 1-5  php /fulldirectorypath/hhslunchbalance/start.php`
<p>
Save the file!
<p> You will now receive notifications via the options you enabled previously at 12:40pm every weekday

#That's All!
<p>You can manually run the program at any time by using `php gencookie.php` then `php start.php`. If you have any issues while setting this up, please submit a github issue with any information you can provide.