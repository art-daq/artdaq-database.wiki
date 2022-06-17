results returned in a csv format:

    <code class="csv">
    MyTestVersion0045,MyTestVersion002,
    </code>

results returned in a GUI JSON format:

    <code class="json">
    {
       "search":[
          {
             "name":"MyTestVersion0045",
             "query":{
                "collection":"Boardreaders",
                "dataformat":"gui",
                "operation":"load",
                "filter":{
                   "version":"MyTestVersion0045",
                   "configurable_entity.name":"Bordreader_mu2edaq02"
                }
             }
          },
          {
             "name":"MyTestVersion002",
             "query":{
                "collection":"Boardreaders",
                "dataformat":"gui",
                "operation":"load",
                "filter":{
                   "version":"MyTestVersion002",
                   "configurable_entity.name":"Bordreader_mu2edaq01"
                }
             }
          }
       ]
    }</code>
