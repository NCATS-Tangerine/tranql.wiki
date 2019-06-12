**Minor Issues**

* Minimizing the legend sometimes leaves two minimized bars. May have to do with an interaction with schema display.
* For now, let's hide
  * Annotation
  * The bar graph

**Project Structure**

* Create a GitHub link in the repo from the docker tree to the tranql source code for requirements.txt

**Unified Schema**

Use TranQL's schema mechanism to address all existing KGS compliant reasoners.

We can currently invoke Robokop and ICEES. The next step is to invoke additional reasoners conforming to the KGS spec. These include Indigo and RTX. See the [API registry](https://github.com/NCATS-Tangerine/translator-api-registry) for details on their APIs. Tasks include:
* Locate the schema URL for each
* Create sample requests establishing KGS compliance
* Create a TranQL backplane endpoint for each managing version incompatibilities.
* Test direct queries to each backplane endpoint (indigo, rtx).
* Test incorporation of each reasoner into a schema based query.

