## load_configuration

The **load_configuration** function is used for reading back an existing
configuration document from the artdaq database. Users should use this
function to retrieve a single configuration document, for example, an
eventbuilder configuration for mu2edaq01 in a FHICL format. The function
accepts search criteria for finding and retrieving a database record
containing a configuration document and returns a pair of a boolean and
a string.

    <code class="cpp">
    std::pair<bool, std::string> load_configuration(
      std::string const& search_filter);
    </code>

### **Argument:**

**search_filter** - a non-empty string argument containing a JSON object
whose members must conform to the *database API* grammar. The argument
should have enough details to *uniquely* identify the requested
configuration record.

**Example:**  
{{include(ArtdaqDatabaseAPI_storeconfiguration-loadaction)}}

### **Returned value:**

Returns a pair of a boolean and a string.

The first element of the pair is “true” if the function succeeded, and
is “false” otherwise.

If the first element is “true”, then the second element of the pair
contains the body of the requested configuration record. Otherwise, the
second element contains an error message.

Users can override the format of the returned configuration document
from its original to the internal database JSON or the GUI JSON format.

**Example:**{{include(ArtdaqDatabaseAPI_errormessage)}}

Note: *The returned configuration document should be semantically
identical to the original one.*
