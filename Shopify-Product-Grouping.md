# Shopify Product Grouping
Step-by-step guide to implement product grouping into any Shopify theme.

- [Overview](https://github.com/dreamship-dev/dream/wiki/Product-Grouping/_edit#overview)
- [Theme Setup](https://github.com/dreamship-dev/dream/wiki/Product-Grouping/_edit#theme_setup)
- [Product Grouping](https://github.com/dreamship-dev/dream/wiki/Product-Grouping/_edit#product_grouping)
- [Customization](https://github.com/dreamship-dev/dream/wiki/Product-Grouping/_edit#customization)
- [Limitations](https://github.com/dreamship-dev/dream/wiki/Product-Grouping/_edit#limitations)


<br>

## Overview
Product grouping effectively allows sellers to bypass the 100-variant limit by showing similar designed products on the same page in the same way a product option (color, size, etc.) is displayed. Grouped products can also be shown as thumbnail images.

The grouping is controlled using product `tags` in Shopify and can easily be edited in Shopify for any product.

![](https://i.ibb.co/KbX3YQp/ezgif-com-optimize.gif)

###  


<br>

## Theme Setup

### 1. Setup


<br>

## Product Grouping
The grouping of products is controlled using product `tags` in Shopify and can be added to any product.

**Note: Dreamship will automatically add group tags to products uploaded via the bulk uploader**


### Group tag naming


<br>

## Customization

### Product Name
The current

Inside of `collection.json.liquid` you will see the following code:
```
{%- if product.metafields.dreamship.product -%}
  {%- assign title = product.metafields.dreamship.product -%}
{%- else -%}
  {%- assign title = product.title -%}
{%- endif -%}
```

<br>

## Limitations

**Product Grouping Limits**
The current product grouping code supports up to 50 grouped products.

**Grouped Products Don't Load**
In rare cases (<1%), the javascript used to load the grouped products will not execute on the page.
More works needs to be done to determine the root cause and fix the issue. 
If you are able to successfully reproduce the error please reach out to dev@dreamship.com.

