h1. FCS - Federated Content Search

h2. Endpoints

Currently there are the following three endpoints at the production environment:

* *http://lindat.mff.cuni.cz/services/fcs-bonito* - endpoint for the Bonito corpus manager in Brno (MUNI)
* *http://lindat.mff.cuni.cz/services/fcs-kontext* - endpoint for the LINDAT KonText corpus manager (ÚFAL)
* *http://lindat.mff.cuni.cz/services/fcs* -  alias for fcs-kontext

These endpoints are defined on the server lindat.mff.cuni.cz in /etc/apache2/ufal-proxies.conf
fcs-kontext  endpoint forwards requests to kontext server on quest.

The testing environment has one endpoint, which is

* *http://ufal-point-dev.ms.mff.cuni.cz/services/fcs*

This endpoint forwards requests to kontext-dev server on quest.

h2. Introduction 

h3. FCS

FCS (Federated Content Search) is a protocol built upon SRU/CQL (Search/Retrieve via URL / Contextual Query Language) protocol. See resources below.
FCS is a unified interface that should enable to build metasearch engines and retrieve and present data in unified format.

h3. Aggregator

Aggregator at the University od Tübingen is an example of metasearch engine built upon FCS protocol.

Aggregator has a web user interface here: http://weblicht.sfs.uni-tuebingen.de/Aggregator/

At the moment, only the @fcs-bonito@ endpoint is being used.

h2. Implementation

h3. Interface

FCS endpoint is implemented in *KonText* source code as an single action named *fcs* in "lib/actions.py":https://redmine.ms.mff.cuni.cz/projects/lindat-services-kontext/repository/entry/lib/actions.py?rev=lindat-release-0.5.x. 
This action is supported by XML rendering template in "templates/fcs.py":https://redmine.ms.mff.cuni.cz/projects/lindat-services-kontext/repository/entry/templates/fcs.tmpl?rev=lindat-release-0.5.x and XHTML rendering template in "templates/fcs2html.tmpl":https://redmine.ms.mff.cuni.cz/projects/lindat-services-kontext/repository/entry/templates/fcs2html.tmpl?rev=lindat-release-0.5.x.

FCS action handles all three possible operations:

* *scan* - lists the resources that can be searched by the endpoint
* *searchRetrieve* - returns the actual result of a search query as a set of hits (or KWICs - Key-Words-In-Context)
* *explain* - returns document that describes server's capabilities but is not implemented yet 

The code in @lib/actions.py@ implements only the interface layer for the operations above. I.e. it checks the correctness of parameters and throws appropriate exceptions.

h3. Operations

The actual operations are performed by calling the following methods in @lib/conclib.py@

* def *fcs_search*(corpus, fcs_query, max_rec, start)
* def *fcs_scan*(corpus, scan_query, max_ter, start)

Where corpus is actually a tuple of corpus handle and corpus name.

The methods above in turn call the lower level manatee libraries.

h3. Templates

Templates are implemented in Cheetah (see http://www.cheetahtemplate.org/learn.html), which is python powered templating engine. 
Any changes to templates requires recompilation of templates which can be performed by running grunt from the top level directory:

pre. ./node_modules/.bin/grunt


h3. Additional information

There is another piece of code in @lib/conccgi.py@

pre. def _requires_corpus_access(self, action):
    return action not in ('login', 'loginx', 'logoutx', 'fcs', 'fcs2html', 'corplist')

which basically tells what actions are callable without specifying corpus and verifying access privileges to that corpus.

h2. Resources

* http://www.clarin.eu/content/federated-content-search-clarin-fcs - Overview
* https://trac.clarin.eu/wiki/FCS - Federated Content Search wiki, specifications and drafts
* http://www.clarin.eu/sites/default/files/Schonefeld_FCS_Specification_and_Software_Components_0.pdf - FCS presentation

* http://www.loc.gov/standards/sru/cql/spec.html - CQL specification
* http://www.loc.gov/standards/sru/sru-1-2.html - SRU 1.2 (current version 2.0) specification

* http://weblicht.sfs.uni-tuebingen.de/Aggregator/ - Aggregator (FCS metasearch engine)

* http://clarin.ids-mannheim.de/srutest/app/ - CLARIN-FCS endpoint conformance tester can be used to check compliance with the specification