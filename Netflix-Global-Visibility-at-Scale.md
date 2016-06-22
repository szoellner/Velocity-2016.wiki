Business insights + Operational Insights

Operational insights - what's missing:
* Granularity of data - can't see a single customer in a single part of the world have a problem
* Latency - data not arriving fast enough
* Perspective - usually from the service owner; consumer of data may only want part of the data
* Context - data without context is partially useful, not fully

They built:
* Stream processing platform foundation = Mantis -> high thruput, low latency, cost efficient. Also provides data filtering at source (perspective)
* Fine grained event streaming query - UI and CLI on top of Mantis, looks like a UI for constructing queries, then with a JS data mapper capability to go to finer grain.  Capabilities include Persistance, on-demand metric definition
* Aggregate Health Dashboards - helps provide context, marry real time and historical data