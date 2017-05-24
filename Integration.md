#TODO #INPROGRESS


# SlimFramework v2+

Add to your **dependencies.php**
```ini
    $container['translator'] = function ($c) {
        $settings = (new MultilangAny\Settings())
            ->setIsProduction(true)
            ->setLanguageFilesPath(__DIR__ .'/../lang/');

        return new MultilangAny\TranslatorAPI($settings);
    };
```


# Htaccess
Add to your **.htaccess**
```ini
RewriteEngine On
# In some cases you have to add your path
RewriteBase /

RewriteCond %{HTTP:Accept-Language} ^en [NC]
RewriteRule ^$ https://yourwebsite.domain/en/ [L,R=301]

RewriteCond %{HTTP:Accept-Language} ^de [NC]
RewriteRule ^$ https://yourwebsite.domain/de/ [L,R=301]

# ?lang=$1 or your configured paramter in the Translator Config
RewriteRule ^(en|de)/(.*)$  $2index.php?lang=$1 [L,QSA]

RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [QSA,L]
```