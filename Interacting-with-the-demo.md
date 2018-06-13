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

For any of the following commands to work, it's necessary to access the `babel` Docker container:

    docker exec -it babel /bin/bash

Once inside the container, we can run any of the following

## Viewing data sources
It is possible to view the data sources, and associated meta data schema templates for an app by running the `sources` command:

    babel sources [app_account]

Where `[app_account]` is the EOS account name of the App's Unification Smart Contract

for example:

    babel sources app1

will return information about the data App1 is making available in the Unification ecosystem (from its own sources), in addition to any data it may be requesting from other Apps in the Unificaiton ecosystem. In this case, App1 is only using its own database, and is not requesting data from any other apps

    babel sources app3

In this case, we can see that App3 is not making any of its own data available in the ecosystem, but is requesting data from app2 and app3.

All of this data is being held in the App's Unification Smart Contract, and `babel` is querying the Smart Contract.

## Viewing permissions

There are currently three users in the demo environment, imaginatively called `user1`, `user2` and `user3`. We can simulate a user viewing the permissions they have granted/revoked for an app with the `permissions` command

    babel permissions [user_account]

Where `[user_account] is the EOS account name for the user (for example, `user1`). This will return a list of permissions the user has applied to all apps in the demo environment, for example:

    babel permissions user1

simulates `user1` viewing their permissions in the ecosystem

## Viewing UND Balance

The `balance` command can be used to simulate a user viewing their UND Token balance:

    babel balance [user_account] [wallet_password]

Where `[user_account] is the EOS account name for the user (for example, `user1`), and `[wallet_password]` is the, well, Wallet Password. Here's a list of wallet passwords configured for the demo environment:

    user1: PW5KZ2g5KuwVw2QhjNGn9aBbiSGsf3uq5HTigWohM6P7H767kw3dx
    user2: PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG
    user3: PW5KfhcoCs5yV7wLTWWh97fZbf9jshHZL7vD9tQARfpCGVnDyA95t

For example,

    babel balance user2 PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG

will return the UND balance for `user2`

## Changing UApp access permissions

We can simulate users within the ecosystem granting and revoking access to their data held within Apps.

**Grant Access**

The `grant` command can be used to simulate a user granting access for an App to access their data in another App:

     babel grant [providing_app] [requesting_app] [user_account] [wallet_password]

For example, `user2` wishes to grant `app3` access to their data held in `app1`:

     babel grant app1 app3 user2 PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG

**Revoke Access**

Similarly, the `revoke` command can be used to simulate a user revoking access to their data:

    babel revoke [providing_app] [requesting_app] [user_account] [wallet_password]

For example, `user2` wishes to revoke access for `app3` to their data held in `app1`:

     babel revoke app1 app3 user2 PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG

## Transferring UNDs

Assuming a user has enough UNDs, they can transfer them to another user using `babel`

    babel transfer [from] [to] [amount] [wallet_password]

For example, `user1` transfers a _whopping_ 1UND to `user2`

    babel transfer user1 user2 1 PW5KZ2g5KuwVw2QhjNGn9aBbiSGsf3uq5HTigWohM6P7H767kw3dx

`[amount]` can be an integer, or a float (up to 4 decimal places).

# Haiku Command Overview

The `haiku` CLI tool can be used to simulate the actions a Haiku Server will undertake in order to request data from another App's Haiku Node, decrypt and view the data, and automatically transfer UND rewards to users/Apps when data has been received.

## Requesting data

## Decrypting and Viewing Data

# Full Demo Example

We are going to demonstrate App3 consuming data from App1 and App2, and in the process modify some user permissions to show how data access can be controlled by the user.