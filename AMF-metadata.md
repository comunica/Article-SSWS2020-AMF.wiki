The way Vander Sande et al. make use of AMFs involves exposing an AMF, such as a Bloom filter,
for each variable triple component in a TPF response.
For example, if the query `ex:mysubject ?p ?o` is sent to a TPF server,
then the response could contain a Bloom filter for `?p` and one `?o`.
The Bloom filter for `?p` contains all predicates that have `ex:mysubject` as subject,
and the Bloom filter for `?o` similarly contains all objects that have this same subject.
Each Bloom filter is populated with RDF terms using server-defined hashing parameters,
so that the end result is a binary blob.
The server shares these parameters in the AMF metadata so that clients can apply the same hashing function
on the RDF terms they want to check membership for.
When a client receives the TPF response for `ex:mysubject ?p ?o`,
it will be able to detect and download these two Bloom filters.
If during query execution the client needs to do a membership check against this pattern,
for example for `ex:mysubject rdf:type foaf:Person`,
the client can first do a pre-filtering step by looking for `rdf:type` in the first AMF,
and `foaf:Person` in the second AMF.
If any of these checks fail, this means that this triple definitely does _not_ exist in the dataset,
and the actual membership HTTP request can be skipped.

Listing 1 shows an example of what this AMF metadata can look like in a TPF response for the query `ex:mysubject ?p ?o`.
Concretely, the AMF metadata resides in the `<#metadata>` graph of the TPF HTTP response,
which can contain other non-AMF-related elements such as `void:triples`.
The available AMFs for a given response are defined via the predicate `ms:membershipFilter`,
and the triple pattern component they apply to is indicated via `ms:variable`.
As the approach from Vander Sande et al. does not include AMFs in-band,
clients must _dereference_ the IRI of the AMF to get its binary contents.
For example, the dereferenced contents of the predicate AMF from Listing 1 can be seen in Listing 2.
Next to the binary contents of the AMF in n base64-encoded form (`ms:filter`), the type of the AMF is indicated `ms:BloomFilter`,
and Bloom-filter-specific parameters are included such as `ms:hashes` and `ms:bits`.

```
@prefix ms: <http://semweb.mmlab.be/ns/membership#>.
@prefix void: <http://rdfs.org/ns/void#>.

<#metadata> foaf:primaryTopic <#fragment>.
<#metadata> {
  <#fragment> void:triples 96300;
              ms:membershipFilter </amf/my-dataset?query=...#predicate>,
                                  </amf/my-dataset?query=...#object>.
  </amf/my-dataset?query=...#predicate> ms:variable rdf:predicate.
  </amf/my-dataset?query=...#object> ms:variable rdf:object.
}
```
**Listing 1**: Self-descriptive AMF metadata in a TPF response for ex:mysubject ?p ?o, which allows intelligent clients to detect, interpret and make use it.

```
</amf/my-dataset?query=...#predicate> a ms:BloomFilter;
  ms:variable rdf:predicate;
  ms:filter "QmF...ZTY"^^xsd:base64Binary;
  ms:hashes "10"^^xsd:integer;
  ms:bits "3451"^^xsd:integer.
```
**Listing 2**: Out-of-band AMF details for the AMF of the predicate component in Listing 1, which exists in the document </amf/my-dataset?query=...#predicate> that can be followed by clients through dereferencing.
