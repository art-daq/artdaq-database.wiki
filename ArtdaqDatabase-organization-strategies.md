This page discusses configuration database organization strategies.

Suppose we have a 3x2x2 artdaq system. It has three Boardreaders
(BR1,BR2 & BR3), two EventBuilders (logical:EVB), and two Aggregators
(AG1 & DL1), one of which is a Datalogger. These seven *enteties* are
configured with seven *user data* blobs, which we represent as
\<<UDBR1>\>, \<<UDBR2>\>, …., \<<UDDL1>\> respectively. At this point,
we are not concerned about the names of files containing *user data*.
However, for completeness, we call them file-br1, file-br2,… file-dl1.
So, we have a directory called “config” with 6 files in it. Please note
that both EventBuilders share the same *user data* file.

# Strategy1: File names become *collection* names.

File names: file-br1, file-br2,… file-dl1.  
Collection names: file-br1, file-br2,… file-dl1.

File names have their corresponding *entity* name at the end. So, we
have a dedicated *collection* for each *entity*. Therefore, we do not
need to rely on the *entities* attribute of a database record for
retrieving *user data*. Furthermore, all subsequent configuration
changes are stored in the same *collection*, which makes it easy to
produce history plots.

# Strategy2: *User data* types become *collection* names, and one record per *entity*.

File names: file-br1, file-br2,… file-dl1.  
Collection names: BoardReaders, EventBuilders, Aggregators.

In this case, collection names do not inherit their names from file
names but correspond to *entity* types. Consequently, the
*entity-to-user_data* relationship moves from the *collection* name to
the *entities* list of a database record. In this strategy, *user data*
is stored in a separate database record for each *entity*. This results
in redundant *user data* if several *entities* have the same. However,
this strategy is more beneficial than the fist one since it has fewer
*collections*, and makes the database less cluttered. The drawback is
that the same configuration value needs changing in all copies of the
same *user data*.

# Strategy3: *User data* types become *collection* names, and entities share a record.

File names: file-br1, file-br2,… file-dl1.  
Collection names: BoardReaders, EventBuilders, Aggregators.

This case is similar to the second one but does not have *user data*
redundancies. The database API provides add/remove capability for the
*entities* list.

# Strategy4: One *collection* stores it all.

File names: file-br1, file-br2,… file-dl1.  
Collection names: physics_configs, calibration_configs.

In this case, the *collection* name no longer represents the *user data*
type, which is stored in the *configtype* field of a database record.
The *entity-to-user_data* relationships can implement Strategy2,3. This
approach is useful for storing configuration data snippets, which are
later combined into the *user data*.
