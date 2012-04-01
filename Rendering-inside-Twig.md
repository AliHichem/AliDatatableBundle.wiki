    <!-- XXX\MyBundle\Resources\views\Module\index.html.twig -->
    
    <!-- include the assets -->
    <link href="{{ asset('bundles/alidatatable/css/demo_table.css') }}" type="text/css" rel="stylesheet" />
    <link href="{{ asset('bundles/alidatatable/css/smoothness/jquery-ui-1.8.4.custom.css') }}" type="text/css" rel="stylesheet" />
    <script type="text/javascript" src="{{ asset('bundles/alidatatable/js/jquery.js') }}"></script>
    <script type="text/javascript" src="{{ asset('bundles/alidatatable/js/jquery.datatable.inc.js') }}"></script>
    <script type="text/javascript" src="{{ asset('bundles/alidatatable/js/jquery.dataTables.min.js') }}"></script>    
    
    {{ datatable({ 
            'id' : 'dta-unique-id',
            'edit_route' : 'RouteForYourEntity_edit',
            'delete_route' : 'RouteForYourEntity_delete',
            'js' : {
                'sAjaxSource' : path('RouteForYour_grid_action')
            }
        }) | raw
    }}