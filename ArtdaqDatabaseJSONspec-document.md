The **document** field contains unstructured user data, which can come
from FHICL, XML or JSON. The database API performs the conversion of
FHICL and XML to JSON and reverses it. For compatibility with MongoDB,
the JSON representation of user data should not exceed 15MB.
