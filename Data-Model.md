We will be mapping the different APIs to a canonical data model.

## Canonical Data Model

* **personID** - A unique identifier for a person.
* **personaID** - A unique identifier for the online presence of a person. This allows for separating out the concernt.
* **platformID** - The platform that the online persona came from. This could be twitter, facebook, yikyak. etc.
* **provenance** - String describing where the data came from. There could be multiple APIs queries against the separate platforms. This could also be a place to capture the granularity and precision of the data. This will allow us to capture different queries that were used to capture data.
* **messageID** - A unique ID of a message.
* **timeOfMessage** - The time that the message was sent in . Can be null.
* **placeOfMessage** - The place that the message was sent from as Lat and Longitude. Can be null.
* **messageString** - The string of the message.

This can be presented as JDBC/ODBC or OData Restful data services leveraging the capabilities of Data Virtualization.