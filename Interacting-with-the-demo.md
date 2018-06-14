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

**It's probably a good idea to open a terminal window for _each_ CLI tool (in addition to the one (hopefully!) already open and running the Docker containers)**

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

Where `[user_account]` is the EOS account name for the user (for example, `user1`). This will return a list of permissions the user has applied to all apps in the demo environment, for example:

    babel permissions user1

simulates `user1` viewing their permissions in the ecosystem

## Viewing UND Balance

The `balance` command can be used to simulate a user viewing their UND Token balance:

    babel balance [user_account] [wallet_password]

Where `[user_account]` is the EOS account name for the user (for example, `user1`), and `[wallet_password]` is the, well, Wallet Password. Here's a list of wallet passwords configured for the demo environment:

    user1: PW5KZ2g5KuwVw2QhjNGn9aBbiSGsf3uq5HTigWohM6P7H767kw3dx
    user2: PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG
    user3: PW5KfhcoCs5yV7wLTWWh97fZbf9jshHZL7vD9tQARfpCGVnDyA95t

For example,

    babel balance user2 PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG

will return the UND balance for `user2`

## Changing UApp access permissions

We can simulate users within the ecosystem granting and revoking access to their data held within Apps. Granting and Revoking permission data is held within the providing App's Smart Contract, and the Haiku Node checks its permissions table with every data request.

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

In order to run any of the `haiku` commands, we need to be within one of the Haiku App Docker containers:

    docker exec -it haiku-[app_name] /bin/bash

Where `[app_name]` is `app1`, `app2` or `app3`, depending on which app is making data requests to other apps, for example:

    docker exec -it haiku-app3 /bin/bash

will dump us in App3's Haiku Docker container.

## Requesting data

Requesting data is one of the fundamental aspects of the system. The `haiku` CLI tool can be used to simulate an App requesting data. Obviously, in the production version, the process of acquiring and validating data will be fully automated once the Haiku Node Server Software is installed and configured, and us running. However, for the prototype/demo, we need to run this manually.

Additionally, it is to be noted that, for the purposes of the prototype, data is currently directly sourced from the database with each data request, and encrypted/sent to the data requester on the fly. Encryption, at this stage, happens at the app level - so, App3 is requesting data from App2, and App2 encrypts the data using App3's public key. The production software will have a more sophisticated encryption and storage mechanism in place.

**Fetching a single user's data**
We can request data from an app for a single user:

    haiku fetch [providing_app] [data_dump_name] --user [user_account]

where `[data_dump_name]` is any `string`, which will be used as the filename to save the data to

For example:

    haiku fetch app2 app2-user1-data1.dump --user user1

will request data about `user1` from `app2`. If `user1` has granted permission for `app3` to access data in `app2`, then the request will be fulfilled: `app2` will process the request, check their Smart Contract to see if `user1` has granted permission to `app3` to access their data, export and encrypt the data, and forward it to `app3`, who will then reward both `user1` and `app2` with the amount of UNDs they have specified in their Smart Contract rewards table.

_In addition to checking user permissions, the Haiku Node will also call MOTHER (the Unification controlled "central" Smart Contract) to see if the requesting app is both valid (according to Unification), and their Smart Contract code hash is valid. Any invalid apps, or apps whose deployed Smart Contract code hash does not match that held in Mother automatically have their data requests rejected, before any user permission query even takes place_

**Fetching all available data**

It is also possible to fetch all available data - for example, App3 can request data from App2 for all users who have granted it permission. The production version will have more fine-grained querying, which will allow data to be fetched, for example, for a certain time period, or country (if that data has been made available by the providing app). For the purposes of the prototype, we're just grabbing all available data:

    haiku fetch [providing_app] [data_dump_name]

for example

    haiku fetch app2 app2-data1.dump

## Decrypting and Viewing Data
Once data has been received, it's stored locally in its encrypted format. In order to actually view that data, the Haiku must use its private key to decrypt the data. This can be simulated using the `view` command:

    haiku view [providing_app] [data_dump_name]

where `[data_dump_name]` matches what was passed to the previous `fetch` command

For example:

    haiku view app2 app2-user1-data1.dump

will decrypt and output the data we requested in the previous `fetch` command example, to the console.

Now we know how to interact with the system, **on to a [[Full Demo Scenario]]**