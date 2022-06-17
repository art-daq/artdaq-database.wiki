The **bookkeeping** field maintains the history of global configuration
and alias assignments and allows users to flag *this* configuration as
*read-only* or *deleted*. The database API hides configurations flagged
as *deleted* from all search results and prevents further changes to the
**document**, the **version**, and the **configuration entity** fields
if flagged as *read-only*. Still, users can edit *read-only*
configurations in the web config editor and save them back into to the
database as new versions.
