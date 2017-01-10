## NAPA Installation

Use pip to install the napa package:

    $ pip install napa

NAPA depends on several other packages and these will be installed automatically by pip if they
are not already installed.  

**Required packages:**

* numpy
* scipy
* networkx
* ete2
* joblib
* pyyaml

Note the pip scipy installation can sometimes have issues.  If so, alternate methods of installing scipy may be preferable.  See [scipy install](http://www.scipy.org/install.html) for details.  Then rerun pip install napa.