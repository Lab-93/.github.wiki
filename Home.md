# Welcome to the Lab-93 wiki!
For technical details and usage examples of the different branches and routes off the main site, this is the index to reference.


## Self-Hosted Lab Server System
This whole computer thing to me is like the modern version of a model train set; all I'm really doing is nerding out over the minutiae of
various civil engineering concepts, and applying them to to the way I design my own model civil engineering projects.  It's all very complex,
very involved, and highly intuitive.  Here is the singular most cohesive explanation of what exactly is being done on guyyatsu.me, behind the
scenes.


### The Chase
So it starts with the main host, who has access to all of the credentials to every platform I have the ability to write scripted responses
for.  Of these platforms we have an asset broker, a messenger service, and several data-lakes to pull various tidbits of random information
from.

We also have some supporting services; such as web-servers for routing traffic and indexing endpoints, daemons for executing one-off
scripts, apps for increasing the surface area of our workspace...  I dread the term `fullstack`, but I _do_ segregate my computer system into
general areas depending on what angle you come at them from.

The host leverages its access to these platforms to _infer_ things based on logical statements defined by yours truly.  The hosts ability to
_infer_ things is extended by me taking the time to write out notes pertaining to a given subject in a nuanced manner defined by the most
applicable paradigm.

For example, if I'm learning about database administration then I write my notes on the topic in Python using SQLite3; at the end of the
learning, I have a database ready to be used.

The subjects that most interest me are not starving, and feeling like I know what I'm doing.  Market trading isn't really all that random;
with proper understanding of the ideas behind _how_ to trade and a full commitment to doing your due diligence, you can make the stock market
a full time job.  And as Marissa Tomei once said; `(I) don't wanna be a stock boy, (I) wanna be a stock broker.`