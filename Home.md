# Declarative Notation for Applications (DNA)
In the human body, DNA functions as a set of instructions for development and functioning. This project aims to do the same for software applications. Declarative Notation for Applications (DNA) is designed to be a set of _portable, language-agnostic, structured set of instructions_ for building software.

## Introduction
DNA may be best described as Configuration-as-Code or Specification-as-Code. Engineering teams define business and application logic in a specification (written in JSON/YAML) that can be imported into almost any programming environment. 

![How DNA Works](https://dna.codes/assets/dna-flow-bc1a3d6feb09e3a57f5c96f64a9ec2ecaa2f4325a3876bfcc8d2b7f5ccb0f787.png)

### Objective
Here are the problems DNA aims to solve:
1. **Domain Drift** - Microservices and monoliths alike struggle from disparate object representations and scattered logic and policies.
2. **Language/Framework Lock-in** - Legacy systems that hide business logic in code, preventing organizations from easily transitioning to new technologies.
3. **Troubling Tech Debt** - It often only takes a few months (sometimes even weeks) for a new application to reach troubling levels of technical debt. 

These problems, when experienced together, result in software that is _slow to develop, expensive to maintain, and difficult to modify_. It causes feature development to stall, engineers to burnout, and businesses to bleed money.

Leveraging DNA brings with it some long-overdue (and exciting!) solutions:
1. **Clean Code** - DNA configuration is clean and clear, separating concerns effectively. It is both simple and extensible.
2. **Lasting Legacy** - With business logic in standardized DNA specs that are independent of any technical solution, there's no more lock-in to legacy applications.
3. **AI Assist** - Generation of code, documentation, tests, and even full-blown applications are possible with the guidance and standardization of a DNA spec.

### Basic Structure
DNA, as expressed in a JSON/YAML file, includes these top-level objects:
* **Config** - Describes high-level configuration, like Adapters and Specifications
* **Domain** - The objects, logic and rules for the business domain
* **Application** - Details about the application, including UI, API, and Database concerns
* **Infrastructure** - The specifics on running the application, CI/CD pipelines, and deployment environments

Those objects are expressed in a basic structure.
```yaml
DNA:
  Config: {...}
  Domain: {...}
  Application: {...}
  Infrastructure: {...}
```

## Specification
### Config
The top-level `Config` object defines any configuration needed across `Domain`, `Application`, and `Infrastructure`. That includes the following:
* Specifications
* Adapters
* [Other]

#### Specifications
Although DNA has its own notation, oftentimes engineering teams have standardized on other specifications, like JSON Schema (for expressing schemas), OpenAPI (APIs), or AWS CloudFormation (infrastructure). So long as a specification can be represented in JSON/YAML, it can be leveraged in DNA code.

```yaml
DNA:
  Config:
    Specs:
      - Scope: Domain::Schemas
        Name: JSONSchema::2020-12 # Specific draft version
  Domain:
    Schemas:
      # JSON Schema definitions
``` 

#### Adapters
DNA is obviously written in JSON/YAML, so we need adapters for programming languages and frameworks. Here are some community adapters for turning DNA into applications:
* [rails_dna](#)

```yaml
DNA:
  Config:
    Adapters:
      - Scope: Application::FullStack
        Name: Rails::7.1.0
  Application:
    FullStack:
      # WebUI and API will defer to Rails
    Storage:
      Adapter: PostgreSQL::16.0
``` 

### Domain
The Domain is arguably the most important part of DNA. It describes the operation domain that applications are meant to support. It is made up of the following:
* Objects
* Properties
* Schemas
* Actions
* Policies
* Logic

#### Objects
Objects are the key nouns of the domain, like Products and Orders (eCommerce), Articles (blogging), or Loan (lending). Objects on their own are quite simple, as they are often used as a parent or grouping mechanism for Properties. 

Here's a simple example of an `Article` with a description:
```yaml
Article:
  Description: A blog post
  Properties: ...
```

#### Properties
A `Property`, also referred to as "attribute" or "field" in various languages/frameworks, describes particular traits of an `Object` or `Schema`. Properties can be expressed in two forms: basic and full. 

##### Basic Form
Basic form looks a lot like GraphQL or TypeScript, encapsulating the property name, the data type, and required/optional in one line:

```yaml
Title!: String
Description?: String
DatePublished: Date
```

##### Full Form
Full form extends property definitions to include a description, format, and constraints

```yaml
Title:
  DataType: String
  Required: True
  Description: The title of an article
  Constraints:
    MaxCharacters: 25
    AllowedCharacters: /regex/
```

Given the `Article` object, here is an example with properties (in basic form):

```yaml
Article:
  Description: A blog post
  Properties:
    Title!: String
    Description?: String
    DatePublished: Date
```

#### Schemas
Schemas are typically used (in their serialized forms) in APIs and Events, and they are unique combination of objects and properties. Property definitions within them can be in basic or full form.

```yaml
Schema:
  Name: ArticlePublished
  Version: 1.0
  Properties:
    Title!: String
    DatePublished: Date
    Authors: [Author]
  Objects:
    Author:
      Id!: Integer
      Name!: String
```

#### Actions
Actions describe the work that needs to be performed. They are driven by verbs and can exist at various levels:
* **Module** - A collection of actions but no instances
* **Class** - Like a module (has actions) but can also generate actions on instances
* **Instance** - Actions for an instance of an object

##### Conventions
The following conventions allow for seamless handling of actions: [Verb][Noun] or [Verb][Noun][Attribute]

`ChangeProductPrice` - A method for modifying the price of a specific product

`NavigateToProductsPage` - A link that routes to the Products page (WebUI)

The above action titles are pretty descriptive, but even more specificity enhances our ability to automate action functionality:

`SetProductStatusToOutOfStock` - Scopes changes on a product's status attribute to "out of stock"

`NavigateToProductsPageRecommendedAnchor` - Routes to the Recommended anchor on the Products page (WebUI)

#### Policies
```yaml
# Give engineering admins ability to manage EC2 instances on Dev account
Rule: Permit
Principal: Role::Engineering::Admin
Action: ["Create", "Read", "Update", "Delete"]
Resource: AWS::Service::EC2::Instance
When:
  Resource: AWS::Account
  Operator: Equals
  Value: 1055599884 # Dev account
```

##### Access Controls
Need to support the following:
* Platform Access - Is this user blocked from the platform entirely or can they access it? (IdP-level and/or VPC/firewall check)
* Service/App Basic Access - Is this user allowed to access this service/application, like the Product Catalog, Shipping Admin Site, etc.? (Service-App level check or one level upstream, RBAC)
* Service/App Capabilities - What exactly is the user allowed to do once inside of the Product Catalog or Shipping Admin Site? (App-level check, ABAC)
* Data Access - Can a user access all data on a resource, only the data it owns, etc.? (App-level check, ReBAC)

#### Logic
We need to be able to standardize logic in a way that can be reliably imported into various contexts. Similar to policies, we need to support conditions (if/then) and context (variables). Additionally, we need to be able to express calculations.

#### Example: The Sonic Problem
A great example is what we might call The Sonic Problem. The drive-in restaurant once offered "half price burgers on Tuesday nights through the mobile app." This promotional offer offers layers of business and technical complexity:
1. **Half price** - Half of what price? We could assume half of the standard price, but is that different in each state?
2. **Burger** - What is a burger versus a sandwich? Does this apply to meals or only entrees?
3. **Tuesday night** - What is meant by "night" (after 5pm)? When does "night" end? Is this between 5pm and close (10/11pm) local time? 
4. **Mobile app** - Will the mobile app have a local (to the device) copy of the pricing logic? The API should be the authority (to avoid spoofs from the web app), but how can we distinguish where the request is coming from?

Let's say that Sonic has a Ruby/Rails API, a JavaScript-based Web UI, and Android (Java) and iOS (Swift) mobile apps. Here's what a typical implementation might look like in the API:

```ruby
# assuming standard_price already set and the context object comes from request params
class Entree < ApplicationRecord
  def price=(context)
    if self.type == "burger" && context.source_type == "mobile" && context.local_time.hour >= 17 context.local_time.hour <= 23
      standard_price * 0.5
    else
      standard_price
    end
  end
end
```
**Problems with this approach**

1. This logic is only in Ruby. We might need to duplicate this logic in a Java (Android), iOS (Swift), and to a limited degree, the Web UI (JavaScript). The likelihood of that logic getting out of sync is pretty high.
2. As pricing logic scales or as new promotions come and go, this logic will become a giant mess. *Note: To make this logic really dynamic, you'd want pricing to be database-driven. For the sake of discussion, we're limiting this to the context of a code-oriented solution.*

**DNA Logic**
```yaml
# assumes DNA::Domain namespace
Actions:
  SetPrice:
    With:
      - Name: EntreeType
        DataType: String
      - Name: SourceType
        DataType: String
      - Name: LocalTime
        DataType: DateTime
    Value:
      - If:
          And:
            - Expression: EntreeType == "Burger"
            - Expression: SourceType == "Mobile"
            - Expression: LocalTime.Hour >= 17
            - LessThanOrEquals:
                Left: ContextObject.LocalTime.Hour
                Right: 23
        Then: StandardPrice * 0.5
        Else: StandardPrice

```
You may notice the conditions are a mixture of expressions (more concise) and standard notation (more precise and flexible). 

From here, if we wanted the Ruby on Rails API to utilize these instructions, we could have the DNA engine generate methods based on the following:
* `Actions` generate Ruby object instance methods
* `SetPrice` is an easy way to reference the action--it's just a name
* `Property` will determine the actual name of the method (`price`)
* `With` represents arguments passed in (`context`)
* `SetPropertyValue` indicates its a setter (`price=()`)
* `Value` evaluates and returns a value

The end result could either be generated code or something like a mixin (Rails concern). The former would look just like the `Entree` code above, with the `price` setter method in the source code. The latter would abstract away the `price` method.

```ruby
class Entree < ApplicationRecord
  include DNA::Domain::Objects::Entree

  # the price setter method is available through the mixin
end
```

#### Example: Gilded Rose Kata
The [Gilded Rose Kata](https://github.com/emilybache/GildedRose-Refactoring-Kata/tree/main) is a well-known refactoring exercise. Given a markdown specification and starting code with deeply nested conditionals, the idea is to get the code under test and then refactor it. Here's the specification:
```
======================================
Gilded Rose Requirements Specification
======================================

Hi and welcome to team Gilded Rose. As you know, we are a small inn with a prime location in a
prominent city ran by a friendly innkeeper named Allison. We also buy and sell only the finest goods.
Unfortunately, our goods are constantly degrading in quality as they approach their sell by date. We
have a system in place that updates our inventory for us. It was developed by a no-nonsense type named
Leeroy, who has moved on to new adventures. Your task is to add the new feature to our system so that
we can begin selling a new category of items. First an introduction to our system:

	- All items have a SellIn value which denotes the number of days we have to sell the item
	- All items have a Quality value which denotes how valuable the item is
	- At the end of each day our system lowers both values for every item

Pretty simple, right? Well this is where it gets interesting:

	- Once the sell by date has passed, Quality degrades twice as fast
	- The Quality of an item is never negative
	- "Aged Brie" actually increases in Quality the older it gets
	- The Quality of an item is never more than 50
	- "Sulfuras", being a legendary item, never has to be sold or decreases in Quality
	- "Backstage passes", like aged brie, increases in Quality as its SellIn value approaches;
	Quality increases by 2 when there are 10 days or less and by 3 when there are 5 days or less but
	Quality drops to 0 after the concert

We have recently signed a supplier of conjured items. This requires an update to our system:

	- "Conjured" items degrade in Quality twice as fast as normal items

Feel free to make any changes to the UpdateQuality method and add any new code as long as everything
still works correctly. However, do not alter the Item class or Items property as those belong to the
goblin in the corner who will insta-rage and one-shot you as he doesn't believe in shared code
ownership (you can make the UpdateQuality method and Items property static if you like, we'll cover
for you).

Just for clarification, an item can never have its Quality increase above 50, however "Sulfuras" is a
legendary item and as such its Quality is 80 and it never alters.
```

There's a number of ways to express the kata in a DNA spec...
TODO: Describe Gilded Rose in YAML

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
Genome:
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