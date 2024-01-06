# Scratchpad
This page describes potential future functionality...

### Application
```yaml
WebUI:
  Routes: { Path, Type, Title }
  Layouts: { Pages, Partials, Templates }
API:
Storage:
```

### Infrastructure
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