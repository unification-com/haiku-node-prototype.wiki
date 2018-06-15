# Full Demo Example

We are going to demonstrate `app3` requesting and consuming data from `app1`, and in the process modify some permissions to show how data access can be controlled by the _user_, thereby restricting access to their data. Additionally, we will be able to see how both the users and the app providing data will receive UNDs from the app requesting the data.

## 1. Initialise the system

First, open a few terminal windows (or Terminator, with 4 panes). In the **first** terminal, if you haven't already, from the project root, bring up the Docker composition:

    ./run_docker.sh

and wait for the "System Ready" message to fly by...

## 2. Check user UND balances and permissions

Open a **second** terminal window, and get into the `babel` Docker container:

    docker exec -it babel /bin/bash

Let's check a few balances:

    babel balance user1 PW5KZ2g5KuwVw2QhjNGn9aBbiSGsf3uq5HTigWohM6P7H767kw3dx
    babel balance user2 PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG
    babel balance user3 PW5KfhcoCs5yV7wLTWWh97fZbf9jshHZL7vD9tQARfpCGVnDyA95t

They should be 4.000, 2.000 and 0.000 respectively (the `systemtest` ran some data request tests during the demo initialisation, so some users already have a UND balance)

Let's also see their default permissions (as per the demo config)

    babel permissions user1
    babel permissions user2
    babel permissions user3

## 3. Make an initial Data Request

We're going to start off by mimicking `app3`, requesting data from `app1`, using the default configuration in a fresh system. So, in a **third** terminal, run:

    docker exec -it haiku-app3 /bin/bash

Followed by:

    haiku fetch app1 app1-data1.dat

and finally:

    haiku view app1 app1-data1.dat

Looking at the output from the `view` command, we can see that `user1` and `user2` have granted permission to `app3`, and their data is available. `user3` however, hasn't.

## 4. Check user balances

running:

    babel balance user1 PW5KZ2g5KuwVw2QhjNGn9aBbiSGsf3uq5HTigWohM6P7H767kw3dx
    babel balance user2 PW5JRx3hihCz33R9Tm9uTQGPJj7UFA54nUjcgGkq3PYBy5iQXTsCG
    babel balance user3 PW5KfhcoCs5yV7wLTWWh97fZbf9jshHZL7vD9tQARfpCGVnDyA95t

again, should show that they have balances of 6.0000, 4.000 and 0.000 respectively, since `app3` has generously paid `user1` and `user2` 2 UNDs each for their data.

## 5. Modify some permissions

Let's now simulate `user3` granting access for `app3` to access their data in `app1`, while `user1` has decided to shut off their data-tap, and revoke access.

In the `babel` Docker container, run:

    babel grant app1 app3 user3 PW5KfhcoCs5yV7wLTWWh97fZbf9jshHZL7vD9tQARfpCGVnDyA95t

followed by:

    babel revoke app1 app3 user1 PW5KZ2g5KuwVw2QhjNGn9aBbiSGsf3uq5HTigWohM6P7H767kw3dx

Run the `babel permissions` command again to see how they have changed.

## 6. Make a new Data Request

With these new permission changes, let's simulate `app3`, requesting data from `app1` again:

    haiku fetch app1 app1-data2.dat

followed by

    haiku view app1 app1-data2.dat

(note we're saving data to `data2` this time)

We can see this time, that data for `user1` is no longer included, but data for `user3` is. Also, `user3` should now have a UND balance of 2.000.
