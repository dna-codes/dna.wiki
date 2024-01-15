# Declarative Notation for Applications (DNA)
In the human body, DNA functions as a set of instructions for development and functioning. This project aims to do the same for software applications. **Declarative Notation for Applications (DNA)** is designed to be a set of _portable, language-agnostic, structured set of instructions_ for building software.

Here's a small snippet that describes an `ArticlePublished` schema:

```yaml
DNA:
  Schemas:
    ArticlePublished:
      Description: Article is marked as published
      Version: 1.1
      Properties:
        Title:
          Description: The title of a blog post
          DataType: String
          MaxLength: 30
        Published: Boolean
        DatePublished: Date
    ...
```

# Introduction
DNA may be best described as Configuration-as-Code or Specification-as-Code. Engineering teams define business and application logic in a specification (written in JSON/YAML) that can be imported into almost any programming environment. DNA can be used in traditional contexts and is apt for the emerging Generative AI space as well.

## How It Works
DNA can be defined by hand (in YAML files), through a UI ([DNA App](https://dna.codes/)), or GenAI (agents/LLMs/GPTs). Then it can be loaded into language parsers or a GenAI flow and used to generate code, documentation, etc.

![How DNA Works](https://www.dna.codes/assets/dna-flow-c19a4cf40fc47fab31b0d0253685278ec11a84b38ebe17d71ef68bf10cdd72e3.png)

## Scope
At some point in the future, DNA may cover application and infrastructure instructions. For now, it is focused on the core purpose of describing domain logic.

## Use Cases
* **Defining Business Logic** - DNA provides a clear structure for expressing business logic and forms a bridge between product requirements and code.
* **Code/App Generation** - Generate code from a DNA spec in any programming language. Use DNA with AI agents to generate full applications.
* **Shared Object/Schema Library** - Create and share objects/schemas across the frontend and backend or across microservices.
* **Documentation Generation** - Leverage DNA to create documentation of business logic in plain text (for wikis), markdown, or images (for diagrams). 
* **App Modernization** - Use DNA to extract domain logic out of legacy apps so they can be modernized.

## Usage
There are a few key things to keep in mind when defining DNA:

1. Basic & Expanded Form
2. Conventions

### Basic & Expanded Forms
DNA specs can be written in Basic or Expanded form. You can switch between the two as needed.

Basic form is concise, simplifying Objects, for example, down to merely a set of Properties in this format: `PropertyName: DataType`.

```yaml
Article:
  Title: String! # a required field
  Published: Boolean
  PublishedDate: Date
  Comments: [Comment] # a Comment array, one-to-many
```

Expanded form is much more flexible and allows for the addition of a description and constraints (like `MaxLength`). You can also use basic form with expanded DNA.

```yaml
Article:
  Description: A blog Post
  Properties:
    Title:
      Description: The title of a blog post
      DataType: String
      Required: True
      MaxLength: 30
    Published: Boolean # basic form
    PublishedDate: Date # basic form
    Comments:
      DataType: Array
      DataItemType: Comment
     
```

### Conventions

#### Title/Pascal Case
For readability and preservation of business/operational names and titles, as well as flexibility in parsing/translating to target programming languages, DNA uses Title/Pascal case. 

#### YAML vs JSON
YAML was chosen over JSON due to its readability and simplicity in expressing DNA instructions. However, YAML and JSON are almost completely interchangeable, so DNA can be converted to JSON as needed.

# Specification
DNA aims to describe the business domain that applications support. It is made up of the following:
* Objects (v1.0)
* Properties (v1.0)
* Schemas (v1.0)
* Actions
* Policies
* Logic

## Objects
Objects are the key nouns of the domain, like Products and Orders (eCommerce), Articles (blogging), or Loan (lending). Objects on their own are quite simple, as they are often used as a parent or grouping mechanism for Properties.

Objects can be expressed in basic or expanded form. 

```yaml
# basic
Article:
  Title: String
  Published: Boolean
  ...

# expanded
Article:
  Description: A blog Post
  Properties:
    Title: String
    Published: Boolean
    ...
```

## Properties
A `Property`, also referred to as "attribute" or "field" in various languages/frameworks, describes particular traits of an `Object` or `Schema`. Properties typically contain a Name/Key, a Data Type, and an optional comment (for descriptive purposes).

Here's an example (in basic form) using the `Article` object:

```yaml
Article: # a blog post
  Title: String
  Description: String
  Published: Boolean
  DatePublished: Date
```

### Data Types
* `String`
* `Integer` - Reserved for integers, no floats/decimals
* `Number` - Floats/decimals
* `Boolean`
* `Date` - Only date (no time)
* `DateTime` - Date, including Time

### Constraints
Constraints can be added to Properties in any context (Objects, Schemas, Actions, etc.). Types of constraints include the following:

```yaml
# All data types
Required: True|False

# String data type
StringMinLength: Integer # e.g. 5
StringMaxLength: Integer # e.g. 30
StringPattern: /regex/ # e.g. email validation

# Integer data type
IntegerMinimum: Integer # e.g. 0
IntegerMaximum: Integer # e.g. 999

# Number data type
NumberMinimum: Number # e.g. 15.5
NumberMaximum: Number # e.g. 99.9

# Boolean data type
BooleanEquals: True|False # e.g. for ArticlePublished, must be True

# Date data type (not supported in v1.0)
DateMinimum: String # must match DateFormat or default YYYY-MM-DD
DateMaximum: String # must match DateFormat or default YYYY-MM-DD
DateFormat: String # e.g. YYYY-MM-DD (default)

# DateTime data type (not supported in v1.0)
DateTimeFormat: String # e.g. ISO-8601
```

In expanded form, here are some examples of constraints:

```yaml
Article:
  Title:
    DataType: String
    Required: True
    MaxLength: 30
  Description: String
  Published: Boolean
  DatePublished:
    DataType: Date
    DateFormat: YYYY-MM-DD
```

> :warning: Use constraints wisely. A `DateFormat`, for example, may be desirable in a UI or schema context but not in a data storage context. A property may also be `Required` in one context and not in another. When in doubt, err on the side of including constraints in context-specific Schemas or Actions rather than Objects.

## Schemas
Schemas are typically used in APIs and Events, and they are unique combination of objects and properties. Properties can be isolated to the schema or reference an object from the DNA Spec.

Here's an example of an `ArticlePublished` schema:

```yaml
Schemas:
  ArticlePublished:
    Description: An article that has been published
    Version: 1.0
    Properties:
      Title: String! # required property
      DatePublished: Date
      Published:
        DataType: Boolean
        BooleanConstraint: True # "Published" must be true
      TimeStamp: Date
      Authors: [Author] # object on DNA spec
```

## Policies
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

### Access Controls
Need to support the following:
* Platform Access - Is this user blocked from the platform entirely or can they access it? (IdP-level and/or VPC/firewall check)
* Service/App Basic Access - Is this user allowed to access this service/application, like the Product Catalog, Shipping Admin Site, etc.? (Service-App level check or one level upstream, RBAC)
* Service/App Capabilities - What exactly is the user allowed to do once inside of the Product Catalog or Shipping Admin Site? (App-level check, ABAC)
* Data Access - Can a user access all data on a resource, only the data it owns, etc.? (App-level check, ReBAC)

## Logic
We need to be able to standardize logic in a way that can be reliably imported into various contexts. Similar to policies, we need to support conditions (if/then) and context (variables). Additionally, we need to be able to express calculations.

## Example: The Sonic Problem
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

## Example: Gilded Rose Kata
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