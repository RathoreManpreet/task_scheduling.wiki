<p><strong>Step 1:</strong> We have to add the mail username and mail password of mail trap in .env file and if you do not have mailtrap id here is a link: (<a href="https://mailtrap.io" target="_blank">https://mailtrap.io</a>)</p>
<p><code>MAIL_DRIVER=smtp</code></p>
<p><code>MAIL_HOST=smtp.mailtrap.io</code></p>
<p><code>MAIL_PORT=2525</code></p>
<p><code>MAIL_USERNAME=mailtrap_username</code></p>
<p><code>MAIL_PASSWORD=mailtrap_password</code></p>
<p><code>MAIL_ENCRYPTION=null</code></p>

<p>
<strong>Step 2:</strong> Now we have to checked the email command is running or not so typed this command in cli
</p>
<p> 
<code>php artisan email:send</code> 
</p>

<p>
<strong>Step 3:</strong> Uncomment the below code in App/Console/Kernel.php file and change the time in dailyAt function in which command will execute.
</p>

<p> <code>$schedule->command('email:send')->timezone('Asia/Kolkata')->dailyAt('18:09')</code> </p>

<p> <strong>Step 4:</strong> Now open the crontab</p>
<p> <code>crontab -e (for linux and Mac )</code> </p>

<p> <strong>Step 5:</strong> Put this command in crontab and <strong>change the path to your project</strong></p>
<p> <code>* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1</code> </p>

<p> <strong>Step 6:</strong> After step 5 check in the mail trap for email which is executed by the scheduler</p>


