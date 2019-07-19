# Shopify Product Grouping
Step-by-step guide to implement product grouping into any Shopify theme.

- [Overview](#overview)
- [Theme Setup](#theme-setup)
- [Product Grouping](#product-grouping)
- [Customization](#customization)
- [Limitations](#limitations)


<br>


## Overview
Product grouping effectively allows sellers to bypass the 100-variant limit by showing similar designed products on the same page in the same way a product option (color, size, etc.) is displayed. Grouped products can also be shown as thumbnail images.

The grouping is controlled using product `tags` in Shopify and can easily be edited in Shopify for any product.

![](https://i.ibb.co/KbX3YQp/ezgif-com-optimize.gif)


<br>


## Theme Setup

### 1. Setup


<br>


## Product Grouping
The grouping of products is controlled using product `tags` in Shopify and can be added to any product.

**Note: Dreamship will automatically add group tags to products uploaded via the bulk uploader**

![](https://i.ibb.co/8DHfRQG/Screen-Shot-2019-07-19-at-4-14-43-PM.png)

### Group tag naming
Tags must start with `group-` and look like `group-TAG-NAME` where TAG-NAME can be anything you choose.

Works:
`group-3902340209`, `group-tropical-designs`, `group-my_shirt_is_awesome`

Doesn't work:
`GROUP-232332`, `groups-239402`, `group230403`, `group_320420`

### How it works
1. Add the same group tag to every product you want to group together.
2. You're done!

### Advanced: Multiple tags
Group tags can be stacked, allowing you to build special product grouping if needed.
For example, Product 2 will show Product 1 and Product 3 on its page, and show up on both of Product 1 and Product 2's page. However, Product 1 and Product 3 will never be on each other's pages.

Product | Group
--- | ---
Product 1 | group-a
Product 2 | group-a, group-b
Product 3 | group-b




<br>


## Customization

### Product Name
The current name used inside of the dropdown can be customzied.
By default it is the title of the actual product, however, Dreamship typically adds metadata to the product on upload to created a cleaner .

**Using your own metadata:**

Inside of `collection.json.liquid` you will see the following code:
```
{%- if product.metafields.dreamship.product -%}
  {%- assign title = product.metafields.dreamship.product -%}
{%- else -%}
  {%- assign title = product.title -%}
{%- endif -%}
```

Change it to look like:
```
{% if product.metafields.NAMESPACE.KEY %}
  {%- assign title = product.metafields.NAMESPACE.KEY -%}
{%- elsif product.metafields.dreamship.product -%}
  {%- assign title = product.metafields.dreamship.product -%}
{%- else -%}
  {%- assign title = product.title -%}
{%- endif -%}
```

Replace `NAMESPACE` and `KEY` to match the namespaces and keys you used for your metadata.
[Learn more about Shopify metafields](https://help.shopify.com/en/manual/products/metafields)



<br>


## Limitations

**Product Grouping Limits**
The current product grouping code supports up to 50 grouped products.

**Grouped Products Don't Load**
In rare cases (<1%), the javascript used to load the grouped products will not execute on the page.
More works needs to be done to determine the root cause and fix the issue. 
If you are able to successfully reproduce the error please reach out to dev@dreamship.com.

