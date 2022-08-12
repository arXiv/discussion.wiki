Welcome to the discussion wiki!

Suppose this were some documentation on the development plans for arXiv.

Actually, let's put some real doc here:

## Design the datastore
We're going to use GCP Storage for holding arXiv's documents (by documents, we mean the two million plus scientific papers we host, past, present, and future). As we migrate to the Cloud, we intend to use Google's storage buckets to hold the papers, rather than a Linux file system as we presently do. A major reason for this is that GCP storage is 1/10 the price of file storage. A secondary reason might be efficiency -- discrete blob access might be more efficient than file access (this ought to be backed up by actual measurements). But the important property is that we can use Google CDN to directly connect the GCP blobs.

We need to device, document, and implement a naming scheme for the documents in the GCP bucket. There should be a direct algorithmic relationship between the canonical name of an arXiv document and the GCP blob name. In fact, if it's supported, we might just use the arXiv canonical name as the document name (in which case the relationship is "==" in C terminology).

## Configure the CDN 
To operate directly from the datastore. This likely involves some exploration of CDN parameters, particularly related to geographic distribution (arXiv has a very international customer base).

## Design the SQL database for the new schema
We'll be implementing an extended Schema as we move to the cloud. See [https://github.com/arXiv/arxiv-canonical/tree/develop/schema-extended](https://github.com/arXiv/arxiv-canonical/tree/develop/schema-extended). We need to figure out how to represent this in SQL Tables, what to index, what relational constraints (if any) to create, etc.