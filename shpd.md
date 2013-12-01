# shpd.io
This is a free service from Arcus that enables easy access to Shipyard deployments.  This will create a custom wildcard domain of your choosing pointing to your own Shipyard deployment.  From there you can create and expose Shipyard applications to the public.

# Usage
Visit http://shpd.io and login with either Github or Twitter (for the moment).  We require authentication as a way to throttle the number of domains although you can create more than one.  Once logged in, create a new domain.  For the "prefix" enter whatever you like.  This will be used as part of the domain.  For the "target", enter your hostname or IP (i.e. home IP or AWS, etc.).

# Applications
If you used "foo" for the "prefix", the domain would be "foo.apps.shpd.io" along with the wildcard.  So you could create any app under the "foo.apps.shpd.io" domain.  For instance you could create a Shipyard application using the domain "myapp.foo.apps.shpd.io" and it would resolve to your Shipyard instance.

# Disclosure
This is a free service provided by (Arcus)[http://arcus.io].  Please do not abuse the service.  We reserve the right to revoke access to anyone abusing the service.
