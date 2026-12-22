The catalogue records:

**Crawl Target**
> A crawl target is the root of a navigable tree of named items. The identity of a crawl target may be a URL. The nature of the named items and the means by which they may be discovered depend on the nature of the crawl target.

**Crawler**
> Crawling different data sources requires different capabilities. There may be many crawlers capable of crawling a particular data source, each with different capabilities. A crawler is a specific version/build of a piece of software capable of navigating a crawl target and making sightings.

**Crawl**
> A crawl is a best-effort attempt to gather sightings by navigating the tree of a crawl target. A crawl may be bounded by the number of sightings, elapsed time or other criteria. It makes no claim to have seen everything within the tree.
>
> By default, a crawl starts at the root of the crawl target. It may start at any FQN within that target. A crawler may use earlier sightings to decide where to resume a traversal. Each such attempt is a new crawl.
>
> The identity of a crawl is the combination of the crawler ID (including version/build), the starting FQN within its crawl target and the timestamp at which the crawl began.

**Sighting**
> A sighting records observations about an FQN made by a crawler during a crawl. The identity of a sighting is the combination of the crawl ID and the FQN, assuming each FQN is sighted at most once per crawl.
>
> Once a crawler becomes aware of an FQN, it records a sighting even if it encounters an error while examining the item. In that case it records a failed sighting, retaining what it learned about the item and identifying the operation that failed, the error message and any available error code.
>
> A successful sighting of an item with content must include the signature of the bytes read during that observation. This applies even to an empty file, whose content is a blob of zero bytes. If the crawler cannot establish the signature, it records a failed sighting without a signature. A signature obtained in a later crawl belongs to that later sighting.
>
> An item without content, such as a folder or a symbolic link, may be sighted successfully without a blob signature.
>
> A sighting may record the nature of the named item and other properties such as those returned by the POSIX `stat()` and `lstat()` functions, including size, ownership, permissions and timestamps. The properties recorded depend on the capabilities of the crawler and the nature of the crawl target.

**FQN**
> A Fully Qualified Name (FQN) identifies a location within the tree of a crawl target, relative to its root. An FQN is meaningful only in the context of its crawl target. The crawler determines its representation. POSIX-style paths are preferred where appropriate.
>
> An FQN has no inherent type or content. These properties are discovered and recorded through sightings. The same FQN may refer to different things over time, and the same blob may be encountered under many different FQNs, within one or across multiple crawl targets.

**Blob**
> A blob is an immutable sequence of bytes, the identity of which is its signature. A blob may be encountered through many sightings, under different FQNs and across different crawl targets. A blob may represent the entire content of a file or content found within another blob, such as an image embedded in a document or a member of an archive. A blob has no inherent name or location.
>
> When a crawler encounters a signature previously unseen in the Catalogue, it should attempt to identify the content type from the bytes using `libmagic` or a similar tool. It records any identification against the blob. An inconclusive result leaves the content type unknown. If the tool raises an error, the crawler records it with the sighting and retains the established signature.
>
> Further analysis may establish or refine properties of a blob, including its content type (expressed using MIME or PRONOM identifiers), independently of the circumstances in which it was discovered.

**Signature**
> A signature identifies a blob and comprises a hash algorithm identifier, the hash value calculated over the bytes of the blob and the length of the blob in bytes. The initial algorithm is SHA-256.
