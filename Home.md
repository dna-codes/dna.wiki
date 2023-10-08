# Declarative Notation for Applications (DNA)
In the human body, DNA functions as a set of instructions for development and functioning. This project aims to do the same for software applications.

It may be best described as Specification-as-Code. Engineering teams define a specification (written in JSON/YAML) that can be imported into almost any programming environment. Here are the problems it aims to solve:
1. **Schema Drift** - Disparate schemas across microservices, front and back end, or tech stacks.
2. **Language/Framework Lock-in** - Legacy systems that scatter/hide operational logic in code, preventing organizations from easily transitioning to new technologies.

## Schemas

### Dates & Times
```json
"date_field": {
  "type": "string",
  "format": "date"
}
```

### Actions
Actions describe the work that needs to be performed. The following conventions allow for seamless handling of actions: [Verb][Noun] or [Verb][Noun][Attribute]

`ChangeProductPrice` - A method for modifying the price of a specific product

`NavigateToProductsPage` - A link that routes to the Products page (WebUI)

The above action titles are pretty descriptive, but even more specificity enhances our ability to automate action functionality:

`SetProductStatusToOutOfStock` - Scopes changes on a product's status attribute to "out of stock"

`NavigateToProductsPageRecommendedAnchor` - Routes to the Recommended anchor on the Products page (WebUI)