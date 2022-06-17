**User Data** is the ASCII or binary contents of a user provided
configuration file that can be in FHICL, JSON, XML or binary formats.

**Entity** represents anything that receives a *user data* during the
configuration phase. It can be a host name (and a port number), a
process name, or a hardware component.

**Configuration** is a complete set of *user data* for all *entities*,
which are selected for data taking.

**Document** is a configuration database record containing the *user
data* and has the following structure.

    {
      "id" : <unique document id>,
      # [KAB] Can we move configurations here since it is the highest-level grouping?
      "collection" : <collection name>,

      "document": {
          "data": <user data>,
          "metadata": <user data>,
          "comments": <user data>
       },

       "version":<version>,
       "entities":[<entity-1>,<entity-2>,...,<entity-n>],
       "configurations":[<config-1>,<config-2>,.....,<config-n>],
       "aliases":[<alias-1>, <alias-2>,...,<alias-n>],
       "configtype" : <configuration type name>,
       "runs":[<run-1>,<run-2>,...,<run-n>],
       "attachments":[<blob-1>,<blob-2>,...,<blobn-n>],
       "changelog":<list of gui edits>,

       "bookkeeping":{
       "isreadonly":<boolean flag>,
       "isdeleted":<boolean flag>,
       <change history> }
    }

**id** is a 24-byte GUID (globally unique identifier). This a unique
identifier across all records in all databases.

**collection** is a directory, table, or mongo collection containing
documents. In many cases, collections correspond to *user data* types,
but this is not a requirement. Each record must have a collection
assigned - the API typically enforces this.  
Some sample *user data* types include “Board Reader” to identifier

It can contain *documents* with different *user data* types. \[KAB: I’m
confused by the statement that Collections can contain documents with
different user types. This is probably true, the but most typical use of
Collections is to group together documents with the same user type. For
example, all documents with user type of “Board Reader”. We should
probably add additional information on user types. (They are typically
very closely coupled to Collections.)\]

**document** contains the JSON representation of the *user data*.

**version** is a user-defined string that must be unique for all
*documents* in a *collection*. Note that the database does not enforce
the *version* uniqueness.

**entities** is a unique list of entity names. Using it can minimize
*user data* redundancy and reduce the number of configuration edits.

**configurations** is a unique list of named tags (using the analogy
with git here) pointing to this version of *user data*. *Configurations*
must be unique with respect to all *documents* in a *collection*. Note
that the database does not enforce the *configuration* uniqueness.

**aliases** is a unique list of named tags pointing to this version of
*user data* that is selected for the “physics” or “calibration” data
taking. *Aliases* must be unique with respect to all *documents* in a
*collection*. While being similar to *configurations*, aliases are not
intended to be used as such. Note that the database does not enforce the
*alias* uniqueness.

**configtype** is an additional qualifier for all configurations in the
*configuration* list, e.g. “DAQ config”, “DCS Config”, etc.

**runs** is a unique list of run names, which used this *document*.

**attachments** is a field reserved for storing *user data* in the
binary format.

**changelog** contains a list of changes to the *user data* made in the
web config editor.

**bookkeeping.isreadonly** is a special field that makes the entire
database record to be read-only to the database API.

**bookkeeping.isdeleted** is a special field that causes the database
API to remove this database record from all search results.
