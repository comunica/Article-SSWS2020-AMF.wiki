# Triple-based AMF Algorithm

```
prefix dbo: <http://dbpedia.org/ontology/>
prefix dbr: <http://dbpedia.org/resource/York>
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?p ?c WHERE {
  ?p a dbo:Artist.         # tp1
  ?p dbo:birthPlace ?c.    # tp2
  ?c rdfs:label "York"@en. # tp3
}
```
**Listing 1:** SPARQL query that finds all artists born in cities with the name “York”.

Using the default TPF algorithm, the query from Listing 1
will be executed by recursively identifying the triple pattern with the lowest estimated cardinality,
and applying its bindings to the remaining triple patterns.
In this case, it will start by fetching the cardinalities of the four patterns,
which are exposed by the TPF server.
In this case, these are `{(tp1, 96300), (tp2, 625811), (tp3, 2)}`.
Since `tp3` has the lowest cardinality estimate, its 2 bindings are applied to the remaining triple patterns,
and the resulting queries are handled recursively.
For example, for `?p = dbr:York` the resulting query can be found in Listing 2.

```
SELECT ?p WHERE {
  ?p a dbo:Artist.            # tp'1
  ?p dbo:birthPlace dbr:York. # tp'2
}
```
**Listing 2:** The SPARQL query from Listing 1 instantiated with ?p = dbr:York.

The same process will repeat for each of these queries.
For example, for the query in Listing 2,
we may get `{(tp'1, 96300), (tp'2, 207)}`,
so we continue with `tp'2`.
For example, for the first binding of `?p`, we may find `dbp:Adam_Thomas`,
which results in the query with the single fully-materialized triple pattern `dbp:Adam_Thomas a dbo:Artist`.
Each of these 207 queries are so-called _membership queries_,
as they check the presence of this triple in the dataset.
Since TPF works over HTTP, this large number of membership queries requires an equal number of HTTP requests,
which forms the main bottleneck of the execution process.

The way Vander Sande et al. solve this problem,
is by exposing AMFs for each of these triple patterns for which membership queries will be tested,
such as `?p a dbo:Artist`.
This is done by including an AMF—such as a Bloom filter—in the metadata of the TPF response for `?p a dbo:Artist`.
Before sending the 207 membership queries as HTTP requests,
each binding for `?p` will be first run through the AMF.
If it produces a true negative, then the HTTP request will _not_ be executed,
otherwise an HTTP request is required to check if it is a true or false positive.
The lower the error rate of the Bloom filter, the more true negatives can be filtered out this way.
Since false negatives are not possible, and positives still require an HTTP request, query result correctness is not affected.

# BGP-based AMF Algorithm

Unfortunately, the algorithm by Vander Sande et al.
does not fully exploit the potential of AMFs during query execution over TPF interfaces,
as it only considers fully materialized triples,
and does not consider earlier filtering higher up in the query plan.
For example, let us consider the query from Listing 3.

```
SELECT ?p ?s ?m WHERE {
  ?p dbo:almaMater ?s.           # tp1
  ?s dbo:motto ?m.               # tp2
  ?p dbo:birthPlace dbr:York.    # tp3
  ?p dbo:occupation ?occupation. # tp4
}
```
**Listing 3:** SPARQL query that finds the occupation of all people born in York, together with the motto of their alma mater.

For this query, the cardinality estimates are `{(tp1, 121707), (tp2, 41172), (tp3, 236), (tp4, 330413)}`.
Since `tp3` has the lowest cardinality,
its 236 bindings are applied to the remaining patterns.
For example, for `?p = dbr:Peter_John_Allan` the resulting query can be found in Listing 4.

```
SELECT ?p ?s ?m WHERE {
  dbr:Peter_John_Allan dbo:almaMater ?s.           # tp'1
  ?s dbo:motto ?m.                                 # tp'2
  dbr:Peter_John_Allan dbo:occupation ?occupation. # tp'3
}
```
**Listing 4:** The SPARQL query from Listing 3 instantiated with ?p = dbr:Peter_John_Allan.

Of these 236 queries, only 18 will actually find a result,
since most people do not have values for `dbo:almaMater` and `dbo:occupation`.
And if people have a value for these two patterns, the number of results is typically not more than one.
These two patterns resemble membership queries, but with non-fully-materialized triple patterns.
As such, these are not considered by the algorithm from Vander Sande et al.

One of the goals of this work is to introduce an extension to this algorithm
so that these cases are also considered by making use of AMFs.
Concretely, before sending the 236 sub-queries,
we propose to make use of the AMFs from `tp1` and `tp4`,
and filter out each `?p` binding that results in a true negative.
Since these 236 queries would normally result in even more recursive sub-queries and HTTP requests,
the impact of filtering at this higher level in the query plan
can become very significant.
As such, we propose to make use of AMFs at a higher level in the query plan
in the scope of the whole BGP,
instead of just for low-level triples.