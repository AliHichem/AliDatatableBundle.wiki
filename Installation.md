Include the source to your deps files

    [AliDatatableBundle]
        git=git://github.com/AliHichem/AliDatatableBundle
        target=bundles/Ali/DatatableBundle

install the bundle

    $ bin/vendor install

register the bundle
    
    public function registerBundles()
    {
        $bundles = array(
            ...
            new Ali\DatatableBundle\AliDatatableBundle(),
        );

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
