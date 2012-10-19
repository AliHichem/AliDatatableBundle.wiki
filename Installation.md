### Using composer (Symfony > 2.0)

Add datatable bundle in your composer.json as below:

    "require": {
        ...
        "ali/datatable": ">=v1.3.2"
    }

Update/install with this command:

    php composer.phar update ali/datatable

### Using native symfony2 installer (Symfony < 2.1)

Include the source to your deps files

    [AliDatatableBundle]
        git=git://github.com/AliHichem/AliDatatableBundle
        target=bundles/Ali/DatatableBundle

install the bundle

    $ bin/vendor install

## Enable the bundle

register the bundle
    
    public function registerBundles()
    {
        $bundles = array(
            ...
            new Ali\DatatableBundle\AliDatatableBundle(),
        );

(only for symfony < 2.1 )
add the namespace to the autoloader

    $loader->registerNamespaces(array(
        ...
        'Ali'              => __DIR__.'/../vendor/bundles',
    ));

include the service file to your config.yml

    imports:
    - { resource: "@AliDatatableBundle/Resources/config/services.yml" }

generate the assets symlinks

    $ app/console assets:install --symlink web