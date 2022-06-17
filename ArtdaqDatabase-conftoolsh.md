    Usage: conftool.py [operation] [config name prefix]

    Example:
     conftool.py exportConfiguration demo_safemode00003
     conftool.py importConfiguration demo_safemode
     conftool.py getListOfAvailableRunConfigurationPrefixes
     conftool.py getListOfAvailableRunConfigurations
     conftool.py getListOfAvailableRunConfigurations demo_
     conftool.py archiveRunConfiguration demo_safemode 23 #where 23 is a run number
     conftool.py updateArchivedRunConfiguration demo_safemode 23 #where 23 is a run number
     conftool.py getListOfArchivedRunConfigurations 23 #where 23 is a run number
     conftool.py exportArchivedRunConfiguration 23/demo_safemode00003 #where 23/demo_safemode00003 is a configuration name
     conftool.py listDatabases
     conftool.py listCollections
     conftool.py readDatabaseInfo
