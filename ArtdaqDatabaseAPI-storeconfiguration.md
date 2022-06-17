## store_configuration

The **store_configuration** function is used for creating a new or
updating an existing [[ArtdaqDatabaseJSON001\|configuration record]]
in the artdaq database. It converts the user configuration document,
which is the second argument to the function, into a JSON object, embeds
it into a configuration record, and writes it into the database. Users
should use the function to create or update a single configuration
document, for example, a bordreader configuration for mu2edaq02 stored
in a FHICL file. The function accepts two arguments, both of which are
required and returns a pair of a boolean and a string.

    <code class="cpp">
    std::pair<bool, std::string> store_configuration(
      std::string const& action_data, 
      std::string const& configuration_document);
    </code>

### **Arguments:**

**action_data** - a non-empty string argument containing a JSON object
whose members must conform to the *database API* grammar. The argument
should have enough details to insert or update the configuration
document that is given to the function as a second argument.

**Example:**  
{{include(ArtdaqDatabaseAPI_storeconfiguration-actiondata)}}

**document** - a non-empty string argument containing the actual
configuration document that can be in FHICL, XML, or JSON format.

### **Returned value:**

Returns a pair of a boolean and a string.

The first element of the pair is “true” if the action succeeded, and is
“false” otherwise.

If the first element is “true”, then the second element of the pair
contains the result of the conversion from the original configuration
format to JSON and back to the original format. Otherwise, the second
element is an error message.

**Example:**{{include(ArtdaqDatabaseAPI_errormessage)}}

Note: *The returned configuration document should be semantically
identical to the original configuration document given in the second
argument.*
