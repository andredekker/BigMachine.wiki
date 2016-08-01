The Big Machine has multiple data sources, originating from clinical routine, from research and perhaps administration. The Big Machine does not control these sources; departments and individuals will continue to choose the best-of-breed solution which works for them. However the Big Machine needs access to these sources so that at least metadata and statistical data, and perhaps patient-level data, are available. There are a couple of ways to achieve this. 

# Different ways to get data to the Big Machine

## Time-based push to the factory where the Big Machine is hosted
Every day, week etc. the complete dataset (or the new data elements) are pushed from the production system towards a research infrastructure from which the stock of (meta)data is available to the Big Machine.

## Event-based push to the factory
Same as above, but every time a change in the database is made (or based on another trigger) the changed data is sent to the data stock in the factory.

## Time based pull to the factory
Every day, week etc. the Big Machine requests from each source the complete dataset (or the changed data elements) 

## Demand based pull to the factory
If and when the Big Machine needs a certain dataset, it is requested from the source.

# Pros and cons
| Pros | Time-based full data push | Event-based data increment push | Time-based full data pull | Demand-based subset pull |
| :--- | :--- | :--- | :--- | :--- |
| No coding needed at source | - | -- | ++ | ++ |
| No performance risk at source | + | ++ | - | -- |
| Force medical grade engineering to reduce risk | - | -- | + | ++ |
| No need to keep data diary at Big Machine | ++ | -- | ++ | ++ |
| Always the latest data | -- | + | -- | ++ |
| Known when a source is down | ++ | - | ++ | -- |
| Known when a source is stale | + | ++ | + | -- |
| No duplication of data (incl. perceived loss of control) | -- | -- | -- | ++ |
| Need to engage mode 1 for rapid learning healthcare  | -- | - | + | ++ |
