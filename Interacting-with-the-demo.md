### Please ensure you have run through [[Getting Started - Initialising the Demo System]] first - none of the commands below will work unless the Docker containers are up and running!

# Contents

1. [The Babel and Haiku CLI Tools](#The-Babel-and-Haiku-CLI-Tools)
2. [Babel Command Overview](#babel-command-overview)
    1. [Running `babel`](#running-babel)
    2. [Viewing data sources](#viewing-data-sources)
    3. [Viewing permissions](#viewing-permissions)
    4. [Viewing UND Balance](#viewing-und-Balance)
    5. [Changing Uapp access permissions](#changing-uapp-access-permissions)
    6. [Transferring UNDs](#transferring-unds)
3. [Haiku Command Overview](#haiku-command-overview)
    1. [Requesting data](#requesting-data)
    2. [Decrypting and Viewing Data](#decrypting-and-viewing-data)
4. [Full Demo Example](#full-demo-example)

# The Babel and Haiku CLI Tools

The `babel` and `haiku` CLI tools can be used to simulate the behaviour of an end user, and a UApp's Haiku Server respectively.

# Babel Command Overview

As an end user, `babel` can be used to view information what data an App is making available, where it's sourcing and requesting data (e.g. internally from its own database, or from another App), grant or deny access to data (for example, user1 wishes to deny App3 access to any data about them held in App1), view their UND balance, and transfer UNDs to another user

## Running `babel`

Before any of the following commands work, it's necessary to access the `babel` Docker container:

    docker exec -it babel /bin/bash

## Viewing data sources

## Viewing permissions

## Viewing UND Balance

## Changing UApp access permissions

## Transferring UNDs

# Haiku Command Overview

The `haiku` CLI tool can be used to simulate the actions a Haiku Server will undertake in order to request data from another App's Haiku Node, decrypt and view the data, and automatically transfer UND rewards to users/Apps when data has been received.

## Requesting data

## Decrypting and Viewing Data

# Full Demo Example

We are going to demonstrate App3 consuming data from App1 and App2, and in the process modify some user permissions to show how data access can be controlled by the user.