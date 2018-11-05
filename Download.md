All VISO ontology modules can be [downloaded from GitHub](https://github.com/viso-ontology/viso-ontology/tree/master/src/main/resources/modules).

You may also directly retrieve the ontology (modules) from their URI, which is dereferencable and will return the ontology as **application/x-turtle** if you do not explicitly request **text/html** (which will show you the documentation).

So opening http://purl.org/viso/graphic/ with a browser will show you the documentation, while requesting 

``curl -L http://purl.org/viso/graphic/ -H "Accept: application/x-turtle"``

will give you the ontology in turtle serialization instead. Based on this mechanism, you should also be able to point your  development environment such as [Protégé](https://protegewiki.stanford.edu) or [TopBraid Composer](https://www.topquadrant.com) to VISO and let it download the modules.
Let us know about any problems you may experience accessing the ontology with other user agents.