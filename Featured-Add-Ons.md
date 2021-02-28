## Introduction

The featured add-ons list is managed in a YAML file located at `src/data/addons/featured.yaml`. This file is converted into GraphQL at build time using the custom script at `plugins/gatsby-source-kodiaddon/gatsby-node.js`.  This script also pulls the other addon information from the mirrors distro file, and that process is discussed elsewhere.  Note that if you edit this YAML file while running the gatsby development environment, you will need to quit and restart it.  The YAML file is only loaded once at the beginning of the build process.

## Anatomy of the File

The YAML file contains a single list of add-on ids.  The add-on ids in the list are the ones included in the featured add-ons list on the main add-ons page.


## Sample File

```
--- # Featured Addons
addons:
   - plugin.video.tubed
   - screensaver.matrixtrails
   - script.kodi.android.update
   - plugin.audio.radio_de
   - script.tvmaze.scrobbler
```