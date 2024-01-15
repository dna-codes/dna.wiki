# Scratchpad
This page contains notes and potential future functionality...

## Objective
Here are the problems DNA aims to solve:
1. **Domain Drift** - Microservices and monoliths alike struggle from disparate object representations and scattered logic and policies.
2. **Language/Framework Lock-in** - Legacy systems that hide business logic in code, preventing organizations from easily transitioning to new technologies.
3. **Troubling Tech Debt** - It often only takes a few months (sometimes even weeks) for a new application to reach troubling levels of technical debt. 

These problems, when experienced together, result in software that is _slow to develop, expensive to maintain, and difficult to modify_. It causes feature development to stall, engineers to burnout, and businesses to bleed money.

Leveraging DNA brings with it some long-overdue (and exciting!) solutions:
1. **Clean Code** - DNA configuration is clean and clear, separating concerns effectively. It is both simple and extensible.
2. **Lasting Legacy** - With business logic in standardized DNA specs that are independent of any technical solution, there's no more lock-in to legacy applications.
3. **AI Assist** - Generation of code, documentation, tests, and even full-blown applications are possible with the guidance and standardization of a DNA spec.

## Domain
### Actions
Actions describe the work that needs to be performed. They are driven by verbs and can exist at various levels:
* **Module** - A collection of actions but no instances
* **Class** - Like a module (has actions) but can also generate actions on instances
* **Instance** - Actions for an instance of an object

#### Conventions
The following conventions allow for seamless handling of actions: [Verb][Noun] or [Verb][Noun][Attribute]

`ChangeProductPrice` - A method for modifying the price of a specific product

`NavigateToProductsPage` - A link that routes to the Products page (WebUI)

The above action titles are pretty descriptive, but even more specificity enhances our ability to automate action functionality:

`SetProductStatusToOutOfStock` - Scopes changes on a product's status attribute to "out of stock"

`NavigateToProductsPageRecommendedAnchor` - Routes to the Recommended anchor on the Products page (WebUI)


## Application
```yaml
WebUI:
  Routes: { Path, Type, Title }
  Layouts: { Pages, Partials, Templates }
API:
Storage:
```

## Infrastructure
The infrastructure piece of DNA contains the following:
* Environments
* Services
* Configuration

## Usage

### Process
Let's imagine that we'd like to create a simple server-side rendered full stack application with a product catalog, search filters, and product detail. We want it to leverage terraform IaC and have two environments, local and production (deployed on Heroku).

Here is an outline of the steps we might take in composing this application:
1. Create a new Application, title it "Product Catalog"
2. Create a basic "Product" object schema
3. Create domain operations on "Product"
4. Create storage, API, and UI operations for "Product"
5. Create a local and production environment

```yaml
DNA:
  Config:
    Specification:
      Domain: DNA::Domain
        Objects: JSONSchema::2020-12
      API: OpenAPI::3.1.0
      Infrastructure: Terraform # or Pulumi?
  Domain:
    Objects: # uses/expects JSONSchema::2020-12
  Application:
    Config:
      Routes: { Path, Type, Title }
    WebUI:
      Layouts: { Pages, Partials, Templates }
      Actions:
        NavigateTo: # effectively links
    API: # uses/expects OpenAPI::3.1.0
      /products:
        get:
          description: Returns all products
          responses: # API responses
    Storage: { Relational, Document, KeyValue, Column, Graph }
  Infrastructure:
```