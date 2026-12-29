## Open Graph protocol · Independent study guide

[Explore Open Graph protocol in WebVOWL](https://webvowl.thompsonaxiomata.com/#ogp-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#ogp-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/ogp/) · [Publisher resource](https://ogp.me/)

Namespace snapshot · Open Graph protocol contributors. Identifier and relationship diagram of the public RDF namespace. The publisher defines properties without explicit class declarations. [Publisher source](https://ogp.me/ns/ogp.me.ttl)

Inspect the title, image, type and canonical URL a page supplies for a social preview.

```mermaid
flowchart LR
    A["Article page"] -->|"declares"| B["Preview image"]
    B -->|"has description"| C["Alternative text"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [meta/open-graph-protocol](https://github.com/meta/open-graph-protocol) at [`718f79b080`](https://github.com/meta/open-graph-protocol/commit/718f79b0806ec0270d19d6943a01fa733fe9b898). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

---

The files used for hosting http://ogp.me/

If you want to contribute, feel free to send pull requests and discuss any issues in the [Facebook Group](https://www.facebook.com/groups/opengraph/)