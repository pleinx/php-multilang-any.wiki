#TODO #INPROGRESS


# SlimFramework v2+

```ini
    $container['translator'] = function ($c) {
        $settings = (new MultilangAny\Settings())
            ->setIsProduction(false)
            ->setLanguageFilesPath(__DIR__ .'/../lang/');

        return new MultilangAny\TranslatorAPI($settings);
    };
```