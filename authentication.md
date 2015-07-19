Attempting to address [issue](https://github.com/Bushmills/serafena/issues/1), provisions for minimal authentication screening have been added.

The problem: The only restriction at this time is through the list of permitted hosts, taken care of by xinetd. Given that any thusly permitted host can simply signal a request for execution of any command with root privileges on the receiving host, this is clearly not enough. Some better protection against unauthorised requests is needed.   
These, on the other hand, should not bog down neither the sending nor the receiving machine nor increase network load by ping-ponging components of the authentication protocol.  

Currently this method is thought of, to give some protection again unauthorised requests, network sniffing and replay attacks, while not requiring opening any additional network connection:

An additional argument is send with any service request. Instead of

    <service> [arguments]

it becomes

    <request authentication token> <service> [arguments]

The request authentication token can be one of the forms:

    hostname
    hostname:hash
    hostname:hash:hashtype

_hostname_ is the name of the requesting host, thereby neatly solving the problem of providing that bit of information for callbacks. hash is a sha256 hash of   _secret_ XOR UID XOR _random_ XOR _request count_.  
_secret_ is a number between 1 and 2⁶³-1, installed on all participating machines, readable by serafena (supposedly root) user alone.  _random_ is concatenated with resulting hash, serving only as additional factor into hashing, to avoid the hash is result of request count and _secret_ alone.

hash is optional. This allows recipient to respond to service requests by machines which don't know _secret_, should recipient choose to honour the request. Recipient could also decide to answer the request as a less privileged user.

An example of such requests could be hosts asking for bootstrap code to get serafena installed.

When recipient receives a request with an authentication token, its actions are:  
* strip hostname from token
* strip random number from hash
* read count of requests received by the sending host
* read secret
* XOR secret with request count, UID of user permitted to send requests, and with random, then hash the result using the specified hash type (or default)
* compare the result against the received hash
* if they match, the request is authenticated.

sender and receiver of requests maintain their request count - which goes into the hash as protection against replay attacks - independently. receiver may provide a service which returns the current request count for requests from the querying sender, so it can sync with the receiver, should need be. receiver ought to never change request count in any other way than incrementing up to 2⁶³-1, then wrap to 0. request counters should be persistent through reboots. If that's not possible, all hosts should be asked to request their current count upon boot, which is then initialised to a random number.
