Camel sends messages from A to B:

Sender==========Receiver

Why a whole framework for this? Well, what if you have:

many senders and many receivers
a dozen of protocols (ftp, http, jms, etc.)
many complex rules
Send a message A to Receivers A and B only
Send a message B to Receiver C as XML, but partly translate it, enrich it (add metadata) and IF condition X, then send it to Receiver D too, but as CSV.
So now you need:

translate between protocols
glue components together
define routes - what goes where
filter some things in some cases
