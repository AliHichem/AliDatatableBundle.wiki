<br/>
The filtering functionality that is very useful for quickly search through the information from the database  - however the search is only built in one way : the individual column filtering.
<br/><br/>
By default the filtering functionality is disabled, to get it working you just need to activate it from your configuration method like this :
<br/>
    private function _datatable()
    {
        return $this->get('datatable')
                    //...
                    ->setSearch(TRUE);
    }