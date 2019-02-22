**Prerequisites**
-----------------

Before using the package, here is the main files that you need to know:

    ├───config
    │   ├───app.php
    │   └───...
    │   └───simple-passport.php <<<< 1
    └───resources
        ├───js
        ├───lang
        │   └───en
        │   └───...
        │   └───vendor
        │   │   └───simple-passport
        │   │   │   └───en
        │   │   │    │   └───forgot-password.php <<<< 2
        │   │   │    │   └───recover-password.php <<<< 3
        │   │   └───...
        ├───views
        │   └───simple-passport
        │   │   └───forgot-password.blade.php <<<< 4
        │   │   └───recover-password.blade.php <<<< 5
        └───...

1/ **config/simple-passport.php**

In this file you will find the 3 constants :

 - *revocer_url*: This is the **url** that will be accessible from the forgot password button
 - *mail_from*: This is the **mail** that will be displayed as the sender of the forgot password and the recover password mails
 - *mail_from_name*: This is the **name** that will be displayed as the sender of the forgot password and the recover password mails

> Take a look at this file to know more information about how to this constants and how to override them.

2/ **resources/lang/vendor/simple-passport/en/forgot-password.php**

This file contains the forgot password mail translations.

3/ **resources/lang/vendor/simple-passport/en/recover-password.php**

This file contains the recover password mail translations.

4/ **resources/views/simple-passport/forgot-password.php**

This is the mail template for the forgot passport mail.

5/ **resources/views/simple-passport/recover-password.php**

This is the mail template for the recover passport mail.

> You are free to customize all this above files as you want.