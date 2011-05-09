In order to send email via a nonstandard smtp connection in mail you must use the Net::SMTP lib and create a connection. Since we're using gmail we must also use TLS so we can't just use Net::SMTP.start(...) which the plain documentation for Net::SMTP would have us do.

```
smtp_conn = Net::SMTP.new('smtp.gmail.com', 587)
smtp_conn.enable_starttls                                                                                        │             
smtp_conn.start('smtp.gmail.com', 'yay@gmail.com', 'mypassword', :plain)
```

Mail then needs to be configured to use the smtp connection.

```
Mail.defaults do                                                   
  delivery_method :smtp_connection, { :connection => smtp_conn }   
end                                                                
```

Once this is done you can use Mail as normal.

```
mail = Mail.new do          
  to settings[:to]          
  from settings[:from]      
  subject 'test'            
  body 'testing'   
end                         
```