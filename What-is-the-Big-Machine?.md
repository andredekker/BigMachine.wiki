# Goal
The Big Machine's main goal is to enable the use of Big Data to redesign healthcare into a system which is "built to learn" from the data it produces every day in every healthcare organization. 

# History and related efforts
The Big Machine started as an idea developed at UHN by David Jaffray and others. The idea was worked into multiple grants and projects inside UHN. Related efforts outside UHN are the euroCAT project ([link to animation](https://www.youtube.com/watch?v=ZDJFOxpwqEA)) and the Personal Health Train ([link to animation](https://vimeo.com/143245835)[animation](https://vimeo.com/143245835)).

# Perspectives
While the main goal is the same, the Big Machine perceived differently from different perspectives. More specifically the Big Machine is a machine which

# from a strategic viewpoint
* Publishes, discovers and consumes real-time data from “n-of-all” routine healthcare, from life science and from other relevant sources 
* Is driven and operated by users where the primary users are healthcare professional and life scientists
* Is a medical and a scientific device built to learn and to innovate 
* Enables science to use data for learning
* Produces knowledge, insights and new data and feeds this back to science to improve learning
* Allows for discovery of data and for deep linking to underlying data
* Has a feedback loop to routine healthcare of its use of existing data, of the quality of the data in terms of predictive power including the identification of stale data, of its production of new data and of its discovery of new knowledge 

# from a functional viewpoint
* Produces a feature mart where existing data stores are exposed, scored and validated by an “honest data broker” who has no stake in the data 
* Enables data producers to quickly expose their data to other and use the others’ data
* Has a (metadata, ontology) service with which data providers can expose their data without delay using post-exposure normalization if needed
* Enforces crystal clear semantics and syntactic and semantic interoperability between data producers
* Reduces the current fragmented data landscape of UHN while enabling and accelerating bottom-up innovations
* Has a clinical, scientific and perhaps and educational and administrative perspective on the same data

# from a community viewpoint
* Is a FAIRifyer and thus adheres to the FAIR principles (see http://www.nature.com/articles/sdata201618) 
* Provides tools for easy data ingestion and offers BYOD (bring your own data) services 
* Is an open-source, open-innovation, vendor-neutral, multi-platform, multi-language, standards-based software project
* Is inclusive of multiple diseases and can this be used for e.g. cardiology and oncology. 

# from a privacy, governance and regulatory viewpoint
* Protects the privacy and other legitimate interests of the data subject and data provider
* Secures and audits access to data using an industry-standard authentication and role-based authorization

# from a design viewpoint
* Is designed and developed under iterative, rapid development by professional software engineers (not “professorware”)
* Is on the one hand based on extremely strict standards-based, schema-on-write, ontologies-controlled (meta)data CA layer combined with a much more flexible, schema-on-read CP data lake with further, deep content objects and data
* Makes a choice in terms of implementation so that actual solution can be built while continuously questioning that choice
* Is implemented in its first iteration using graph databases (e.g. RDF) for the upper layer and Mongo DB for deep layer
* Is, upon deployment, the whole package of tools, training, platform, services etc.

# from a deployment viewpoint
* Can be hosted on premise, in the cloud and in a hybrid environment
* Can run continuously and unmanned
* Is distributed across the globe and is no one’s property 
* Can be used within UHN and in other institutions globally
* Is part of the live, production environment of a hospital
* Can be supported with an industry-standard medical device level of service according to ISO 13845 and can be redesigned with relative ease under industry-standard IEC62304 quality management principles
