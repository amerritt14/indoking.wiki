# Printful API
The Printful API documentation can be found [here](https://www.printful.com/docs/index).

## Description
Interactors exist for retrieving product information from the Printful store. In the future, I will also want to set up the ability to retrieve ALL products from the catalog, and put the logo on them and generate the mockups for them on the fly as the user is ordering.
For now, it is limited to a pre-defined set of products with logo's already added.

## Usage
The interactor usages are:
* `Api::Printful::Products.perform`
* `Api::Printful::Product.perform(:id)`
### Api::Printful::Products
`Api::Printful::Products.perform` will retrieve a list of all products currently offered. 
### Api::Printful::Product#id
`Api::Printful::Product.perform(:id)` where `:id` is one of the ids found in the results of the `Products` interactor will return the details about that particular product. Every product has a number of variants. Each variant number represents a combination of options.
  For example: variant 1 might represent `{color: white, size: xs}`
         while variant 2 might represent `{color: white, size: s}`
          and variant 10 might represent `{color: cyan, size: m}`
In addition to a variant number, every product will have files attached to them. These files represent the branding to be applied to the product, and the mockup of the product with the branding attached. There can be multiple mockups, for instance shirts could have a front, back, and sleeve branding.