## Introduction

The store is managed in a YAML file located at `src/data/store.yaml`. This file is converted into GraphQL at build time using the custom script at `plugins/gatsby-source-kodistore/gatsby-node.js`.  Note that if you edit this YAML file while running the gatsby development environment, you will need to quit and restart it.  The YAML file is only loaded once at the beginning of the build process.

## Anatomy of the File

The YAML file contains multiple platform distributions that start with `--- # <Item Name>`.  The indentation and beginning punctuation for each line are important, so the advice is to copy an existing distribution if you are creating a new one.  Each item has a sku (which needs to be unique but isn't used anywhere else), sort order, name, icon, and slug (a URL to the item on which ever external store it belongs to).

## Images

The image for an item needs to be downloaded manually and saved in `static/images/store` and then referenced in the YAML file as `/images/store/<imagename>`.

## Sample Item

```
--- # Matrix t-shirt
sku: "tshirt-classic-matrix"
sortorder: 1
name: "Kodi Matrix T-shirt"
icon: "/images/store/classic-tee-matrix.jpg"
slug: "https://teespring.com/kodi-matrix?pid=2"
```