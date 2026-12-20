The catalogue records:

**Crawl Target**
> A crawl target is the root of a navigable tree of named items. The identity of a crawl target may be a URL. The nature of the named items and the means by which they may be discovered depend on the nature of the crawl target.

**Crawler**
> Crawling different data sources requires different capabilities. There may be many crawlers capable of crawling a particular data source, each with different capabilities. A crawler is a specific version/build of a piece of software capable of navigating a crawl target and making sightings.

**Crawl**
> A crawl is the process of gathering a collection of sightings by navigating the tree of a crawl target. A crawl may be bounded by the number of sightings, elapsed time or other criteria. By default, a crawl starts at the root of the crawl target but may start at any location within the tree, for example to resume an earlier traversal. The identity of a crawl is the combination of the crawl target ID, crawler ID (including version/build), ISO-8601 start time, host and process ID.

**Sighting**
> A sighting records observations about an FQN made by a crawler during a crawl. These may include the nature of the named item (file, folder, symbolic link, etc.), an associated blob signature where content is accessible, and other properties such as those returned by the POSIX `stat()` and `lstat()` functions, including size, ownership, permissions and timestamps. A sighting may also record limitations or errors encountered when gathering information. The properties recorded are dependent on the capabilities of the crawler and the nature of the crawl target. The identity of a sighting is the combination of the crawl ID and the FQN, assuming each FQN is sighted at most once per crawl.

**FQN**
> A Fully Qualified Name (FQN) identifies a location within the tree of a crawl target, relative to its root. An FQN has no inherent type or content; these are properties discovered and recorded through sightings. The same FQN may refer to different things over time, and the same blob may be encountered under many different FQNs, within one or across multiple crawl targets. An FQN is meaningful only in the context of its crawl target, and its representation may depend on the nature of that target.

**Blob**
> A blob is an immutable sequence of bytes, the identity of which is its signature. A blob may be encountered through many sightings, under different FQNs and across different crawl targets. A blob may represent the entire content of a file or content found within another blob, such as an image embedded in a document or a member of an archive. A blob has no inherent name or location. Properties of a blob, such as its content type (expressed using MIME or PRONOM identifiers), may be established through analysis independently of the circumstances in which it was discovered.

**Signature**
> A signature identifies a blob and comprises a hash algorithm identifier, the hash value calculated using that algorithm, and the length of the blob in bytes.
