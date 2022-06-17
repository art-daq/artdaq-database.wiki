results returned in a csv format:

    <code class="csv">
    MyConfigurationName001,MyConfigurationName002,
    </code>

results returned in a GUI JSON format:

    <code class="json">
    {
        "search" : [
            {
                "name" : "MyConfigurationName001", 
                "query" : {
                    "dataformat" : "gui", 
                    "operation" : "buildfilter", 
                    "filter" : {
                        "configurations.name" : "MyConfigurationName001"
                    }
                }
            },
            {
                "name" : "MyConfigurationName002", 
                "query" : {
                    "dataformat" : "gui", 
                    "operation" : "buildfilter", 
                    "filter" : {
                        "configurations.name" : "MyConfigurationName001"
                    }
                }
            }
        ]
    }</code>
