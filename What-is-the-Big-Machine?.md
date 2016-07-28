# Overall aim
The Big Machine's main aim is to enable the use of Big Data to redesign healthcare into a system which is "built to learn" from the data it produces every day in every healthcare organization. 

# Specific aims 
While the main aim is the same, the Big Machine will be perceived differently by different stakeholders. Below is a description what the Big Machine from different points of view.

## from a strategic viewpoint
* Publishes, discovers and consumes real-time data from “n-of-all” routine healthcare, from life science and from other relevant sources 
* Is driven and operated by users where the primary users are healthcare professionals and life scientists
* Is a medical and a scientific device built to learn and to innovate ([[more|Medical-Scientific-Device]])
* Enables science to use data for learning
* Produces knowledge, insights and new data and feeds this back to science to improve learning
* Allows for discovery of data and for deep linking to underlying data
* Has a feedback loop to routine healthcare of its
    - use of existing data
    - data quality in terms of predictive power and the identification of stale data
    - production of new data 
    - discovery of new knowledge 
* Has a "Think Big, Start Small, Act Now and Scale Fast" mindset
* Should address all the four barriers associated with sharing data
    - Administrative barrier (I don't have the resources and time to capture and share data), example arguments
        - My goal is to finish my PhD, I don't have time for this
        - In a busy practice I don't have time to capture the stuff you need
        - Your data model deviates too much from mine, it will take me ages to convert the data in the format you want it in
    - Political barrier (I don't want to share the data), example arguments
        - I am worried what you may find that I am doing something wrong in my department
        - I spent a lot of time collecting this beautiful dataset, now you are running with it
        - I have my own research running on this data, I don't want you to compete with me
    - Ethical barrier (I am not allowed to share the data), example arguments
        - I need IRB or similar approval to share the data which I don't have
        - I can't de-identify the data so I am not allowed to share
        - I need a data transfer agreement to share data
        - I need a informed consent of patients to share data
    - Technical barrier (I can't share the data), example arguments
        - The data is so big that I can't get it to you
        - I don't have the technical means to extract and transfer the data to you

## from a functional viewpoint
* Produces a feature mart where existing data stores are exposed, scored and validated by an “honest data broker” who has no stake in the data 
* Enables data producers to quickly expose their data to others and negotiate the use of data of others
* Has a (metadata, ontology) service with which data providers can expose their data without delay using post-exposure normalization if needed
* Enforces crystal clear semantics and syntactic and semantic interoperability between data providers
* Reduces the current fragmented data landscape of UHN while enabling and accelerating bottom-up innovations
* Offers a clinical, scientific and (if needed) an educational and administrative perspective on the same data

## from a community viewpoint
* Is a FAIRifyer and thus adheres to the FAIR principles (see http://www.nature.com/articles/sdata201618) 
* Provides tools for easy data ingestion and offers BYOD (bring your own data) services 
* Is an open-source, open-innovation, vendor-neutral, multi-platform, multi-language, standards-based software project
* Is inclusive of multiple diseases and can thus be used for e.g. cardiology and oncology. 

## from a privacy, governance and regulatory viewpoint
* Protects the privacy and other legitimate interests of the data subject, data provider and data user
* Secures and audits access to data using an industry-standard authentication and role-based authorization
* Can be supported with an industry-standard medical device level of service according to ISO 13845 and can be redesigned with relative ease under industry-standard IEC62304 quality management principles
* Is ready for industrial partner to build services and regulated devices on top of

## from a design and development viewpoint
* Is designed and developed under iterative, rapid development process by a distributed team of professional software engineers (not “professorware”)
* Uses and "Adopt, Adapt and, as a last resort, Develop" approach to maximally leverage other people's work
* Is on the one hand based on extremely strict standards-based, schema-on-write, ontologies-controlled (meta)data CA layer and on the other hand a much more flexible, schema-on-read CP data store with further, deep content objects and data
* Makes a choice in terms of implementation so that actual solution can be built while continuously questioning that choice
* Is implemented in its first iteration using graph databases (e.g. RDF) for the upper layer and Mongo DB for deep layer
* Is, upon deployment, the whole package of tools, training, platform, services, etc.
* Is designed as real-time, direct pull from source with workarounds for situation where this is not (yet) possible

## from a deployment viewpoint
* Can be hosted on premise, in the cloud and in a hybrid environment
* Can run continuously and unmanned
* Is distributed across the globe and is no one’s property 
* Can be used within UHN and in other institutions globally
* Is part of the live, production environment of a hospital
