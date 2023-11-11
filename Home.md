# Declarative Notation for Applications (DNA)
In the human body, DNA functions as a set of instructions for development and functioning. This project aims to do the same for software applications.

It may be best described as Specification-as-Code. Engineering teams define a specification (written in JSON/YAML) that can be imported into almost any programming environment. Here are the problems it aims to solve:
1. **Schema Drift** - Disparate schemas across microservices, front and back end, or tech stacks.
2. **Language/Framework Lock-in** - Legacy systems that scatter/hide operational logic in code, preventing organizations from easily transitioning to new technologies.

## Genome
A "genome" is the full set of instructions (DNA) for an application. It includes these top-level objects:
* **Domain** - The objects, logic and rules for the business domain
* **Application** - Details about the application, including UI, API, and Database concerns
* **Infrastructure** - The specifics on running the application, CI/CD pipelines, and deployment environments

### Basic Structure
Most applications have a basic structure like the (web app) example below.
```yaml
Genome:
  Domain:
  Application:
    WebUI:
      Routes: { Path, Type, Title }
      Layouts: { Pages, Partials, Templates }
    API:
    Storage:
  Infrastructure:
```

## Schemas

### Dates & Times
```yaml
DateField:
  Type: string
  Format: date
```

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

## Adapters
DNA is obviously written in JSON/YAML, so we need adapters for programming languages and frameworks. Here are some community adapters for turning DNA into applications:
* [rails_dna](#)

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

## Logic
We need a way to standardize logic in a way that can be imported into various contexts in a reliable way. Similar to policies, we need to support conditions (if/then) and context (variables). Additionally, we need to be able to express calculations.

### Example: The Sonic Problem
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
# assumes DNA::Domain::Objects namespace
Entree:
  Properties: {...}
  Actions:
    SetPrice:
      Property: Price
      Operation: SetPropertyValue   # a standard operator
      With: ContextObject
      Value:
        - If:
            And:
              - Expression: EntreeType == "Burger"
              - Expression: ContextObject.SourceType == "Mobile"
              - Expression: ContextObject.LocalTime.Hour >= 17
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
