# A step-by-step example of how to edit a configuration from the database

Log onto a machine where the database is installed - e.g., log in as
“pduser” to pddaq-gen02-ctrl0.cern.ch from your CERN lxplus account.
Then set up the environment:

    source ~/.database.bash.rc

  
Among other things, this will put you in the database area on your host
(/home/pduser/daqsw/work-db-dir if you’re pduser on gen02). Now, to get
a list of available configurations, execute the following:

    conftool.sh -o list_global_configs

  
At the bottom of the output, you’ll see a comma-separated list of the
configuration names. To get your hands on the actual FHiCL documents in
a configuration and store them in a directory called <fhicldir>, do the
following:

    conftool.sh -o export_global_config -g <configname> -s <fhicldir>

  
So now, if you cd into <fhicldir>, you’ll see the directory hierarchy
for the FHiCL documents you wish to edit. Go ahead and make whatever
edits you want, as long as the edits are legal FHiCL. To save the new
edits into the database, first make sure you’ve deleted the backups
(i.e., files which end with a “\~”) and then you can use the following
command after cd’ing back to the parent directory of <fhicldir>:

    conftool.sh -o import_global_config -g <newconfigname> -s <fhicldir>

  
One thing to point out is that the configuration name <newconfigname>
(A) can’t contain underscores, (B) requires an integer at the end, and ©
can’t already be used in the database. In light of (B) and ©, it makes
sense, after making edits, to increment the integer at the end of the
configuration name. E.g., if you’ve gotten “standardconfiguration1” out
of the database, and made edits, save the result in the database as
“standardconfiguration2”.
