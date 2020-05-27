# Project Rakan

If you're interested in documentation on deploying all components of this project, please see the [one-deployment documentation](https://github.com/project-rakan/one-deployment/wiki).

## Obtaining Source Code
To obtain the source code, simply git clone our repo. To obtain the source code to build for both the front end and backend, please consult the [one-deployment documentation](https://github.com/project-rakan/one-deployment/wiki).

In addition, the C++ source code requires the [googletest](https://github.com/google/googletest) submodule. If `googletest` already exists in `.gitmodules`, upgrade the submodule with the command `git submodule upgrade --init`. If not, to obtain this submodule, call `git submodule add https://github.com/google/googletest.git` inside `rakan/cRakan/lib`.

## Releases
Always use the latest/stable builds are in `dev` branch. REST API endpoints will not change from `dev` releases without being documented.

## Table of Contents
- [Source code layout](https://github.com/project-rakan/rakan/wiki/Layout-of-Directory-Structure)
- [Building/Running the backend](https://github.com/project-rakan/rakan/wiki/Building-Running-the-Backend) 
- Testing/Contributing Tests
  - [C++](https://github.com/project-rakan/rakan/wiki/Testing-the-CPP-software)
  - [Python](https://github.com/project-rakan/rakan/wiki/Testing-the-Python-Scripts)

