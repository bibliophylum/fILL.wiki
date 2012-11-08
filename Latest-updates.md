
***

2012-11-08:  Request Chains

Ok, this is a big one.  The old structure - a Request containing all conversations between the borrower and all lenders (if one lender said "no", the request would go on to the next lender) was a little awkward for my less-than-stunning SQL-fu.

We now have "request chains", which are collections of related Requests (i.e. each new attempt to fill an ILL becomes a new Request in the chain.

This is a separate idea than "request groups", which are a means of requesting multiple copies of the same title.  (In the default case of 1 copy being requested, we have a group of one).

So:  request_group contains one-or-more request_chains (one chain per copy asked for),
     request_chain contains one-or-more request (one request for each lender (source) tried)

The updates/09-chain-gang.sql will convert an existing fILL db to the new structure.  As it splits Requests into Chains/Requests, it will (of course) have to create new requests (even for closed requests in history); these will end up with negative numbers for their IDs, so as to not conflict with any existing IDs.
