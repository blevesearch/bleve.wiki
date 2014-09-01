The boolean query is useful combination of conjunction and disjunction queries.  The query takes three lists of queries:

* must - result documents must satisfy all of these queries
* should - result documents should satisfy at least `minShould` of these queries
* must not - result documents must not satisfy any of these queries

The `minShould` value is configurable, but defaults 1 if there is at least 1 should query.