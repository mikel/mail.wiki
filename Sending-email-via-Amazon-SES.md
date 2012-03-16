Amazon doesn't support STARTTLS, instead the connection have to start with TLS from the beginning, for which there's a new (https://github.com/mikel/mail/pull/222) option: ```:tls => true``` 

```
Mail.defaults do
  delivery_method :smtp, { 
    :address => 'email-smtp.us-east-1.amazonaws.com',
    :port => '465',
    :domain => 'example.com',
    :user_name => ENV['AWS_SMTP_USER'],
    :password => ENV['AWS_SMTP_PASSWORD'],
    :authentication => :plain,
    :tls => true
  }
end
```
