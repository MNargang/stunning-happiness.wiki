Project:

To build a project that deploys crude IVR to the cloud

Expansion:

To build a project that uses chef to deploy a ruby on rails webservice node that communicates with a programmatically created app on tropo. 

1.0 demo goal:
Admin can spin up between 1 and X functioning nodes and tear them down on ec2.  The master node will spin up and it will hopefully contain one ruby on rails webapp that tropo can connect to.  One ruby on rails auth role, an auth backend ID and PIN (maybe LDAP).  If that is too hard the auth can be a seperate node in a separate cookbook.  
After the master node is initialized the admin app should only spin up slave nodes running the ruby on rails webapp

Use case:  
User knows the access number for one node.  User can call the access number and will be prompted for a ID and then a PIN after being accepted the tropo server will list off the number of total nodes and random other crap and then hang up.

After this add other features to MAYBE add:  Put them here and for 2.0 add them on according to whichever will add maximum impression or bullet points for minimal additional effort:
