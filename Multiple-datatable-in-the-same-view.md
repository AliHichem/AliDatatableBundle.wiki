<br/>
[Link to Header](#header)
To declare multiple datatables in the same view, you have to set the datatable identifier in you controller with "setDatatableId": Each of your databale config methods ( _datatable() , _datatable_1() .. _datatable_n() ) needs to set the same identifier used in your view:
<br/><br/>
**In the controller**
<br/>

    protected function _datatable() 
    {
        // ...
        return $this->get('datatable')
                    ->setDatatableId(dta-unique-id_1')
                    ->setEntity("XXXMyBundle:Entity", "x")
        // ...
    }
    
    protected function _datatableSecond() 
    {
        // ...
        return $this->get('datatable')
                    ->setDatatableId(dta-unique-id_2')
                    ->setEntity("YYYMyBundle:Entity", "y")
        // ...
    }

<br/>
**In the view**
<br/>
## Header
    {{ 
        datatable({ 
            'id' : 'dta-unique-id_1',
            ...
                'js' : {
                'sAjaxSource' : path('RouteForYour_grid_action_1')
                }
        }) | raw
    }}
    
    {{ 
        datatable({ 
            'id' : 'dta-unique-id_2',
            ...
            'js' : {
                'sAjaxSource' : path('RouteForYour_grid_action_2')
            }
        }) | raw
    }}