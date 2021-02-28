## Introduction

The download distributions are managed in a YAML file located at `src/data/distributions.yaml`. This file is converted into GraphQL at build time using the custom script at `plugins/gatsby-source-kodidists/gatsby-node.js`.  Note that if you edit this YAML file while running the gatsby development environment, you will need to quit and restart it.  The YAML file is only loaded once at the beginning of the build process.

## Anatomy of the File

The YAML file contains multiple platform distributions that start with `--- # <Distribution Name>`.  The indentation and beginning punctuation for each line are important, so the advice is to copy an existing distribution if you are creating a new one.  Each distribution has a name, sort order, how to link, and releases. A distribution must have at least one release, although it doesn't have to be the recommended release.  It can be any release.  Releases have ids (required to be recommend, prerelease, or development), name, title, description (mandatory for the **recommend** release, optional for other releases), and downloads (which have a name and a URL).  As mentioned, the description for the **prerelease** and **development** releases is optional. If you do not include one, there is a default description that is used outlining the caveats for using pre-release and nightly builds and the process for reporting issues.

## Sample Distribution
```
--- # Windows Distribution
name: "Windows"
sortorder: 1
howto: "https://kodi.wiki/view/windows"
releases:
  - id: "recommend"
    name: "Recommended"
    title: "Kodi v19.0 (Matrix)"
    description: "The installation of Kodi for Windows is straightforward and like most other Windows applications. Simply download the installer, run it, and follow the prompts."
    downloads:
      - name: "Installer (64BIT)"
        url: "https://mirrors.kodi.tv/releases/windows/win64/kodi-19.0-Matrix-x64.exe"
      - name: "Installer (32BIT)"
        url: "https://mirrors.kodi.tv/releases/windows/win32/kodi-19.0-Matrix-x86.exe"
      - name: "Windows Store"
        url: "https://www.microsoft.com/store/apps/kodi/9nblggh4t892?cid=koditvlinkbadge"
  - id: "prerelease"
    name: "Pre release"
    title: "Kodi v20 Prerelease"
    description: "There are no Pre-release builds available for Kodi v20 at this time."
  - id: "development"
    name: "Development Builds"
    title: "Kodi v20 Nightly"
    downloads:
      - name: "Installer (64BIT)"
        url: "http://mirrors.kodi.tv/nightlies/windows/win64/master/"
      - name: "Installer (32BIT)"
        url: "http://mirrors.kodi.tv/nightlies/windows/win32/master/"
```