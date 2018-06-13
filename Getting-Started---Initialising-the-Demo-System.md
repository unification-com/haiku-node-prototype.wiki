### IMPORTANT: Ensure you have run through [[Installing Prerequisites]] before continuing!

The following instructions assume the reader to be running either Linux, or OSX, and have a good knowledge of running commands in a terminal. A Windows guide will be made available in due course.

First things first: Open a terminal! (We recommend Terminator, since it allows multiple terminal windows)

## Docker Containers Overview

The Haiku Node Prototype implements several Docker containers to simulate different UApp servers within the Unification ecosystem, along with an EOS blockchain (within a nodeos container), keosd container and so on. The following Docker containers are created:

1. db: A single container to house each demo app's source database
2. nodeosd: the EOS Blockchain
3. keosd: contains/controls the users' and apps' wallets
4. haiku-appN: x3, for each of the three demo UApps
    1. haiku-app1: UApp1 - a Fitness app and data producer
    2. haiku-app2: UApp2 - an Imaging app and data producer
    3. haiku-app3: UApp3 - A data consumer app, requesting data from #1 and #2
5. babel: a container which simulates a user and their BABEL Wallet
6. systemtest: used to initialise and test the composition, populate the environment with demo data etc.

### Build the Docker Composition

From the project root (`download_dir/haiku-node-prototype`), simply run:

    make

The first time this is run, depending on your system, this could take anywhere from 5 - 20 minutes, since it needs to configure each container (download and install the containers' dependencies etc.). However, each subsequent `make` should only take a few seconds.

Once the `make` command has finished, you're ready to bring the system up, and begin interacting:

    docker-compose --file Docker/docker-compose.yml up

This will take around 30 seconds or so. It will initialise the demo system, populate the databases, generate the necessary EOS accounts, wallets, UND Token, and so on, and run some unit tests to ensure it's all configured correctly. Once you see the following message, you'll be ready to interact with the demo:

```
==============================================
= HAIKU NODE PROTOTYPE INITIALISED AND READY =
= ------------------------------------------ =
= You can now interact with the demo         =
= system. Read the wiki for more details     =
= on how to interact with the demo           =
==============================================
```

### Bringing the system down

At any time, you can stop the system with `Ctrl-C`

### Subsequent running
After you have initialised the system with the above commands once, it's good practice to remove orphans before bringing the system up again:

    docker-compose --file Docker/docker-compose.yml down --remove-orphans

There is a simple `bash` script included with the demo to cleanly initialise the system:

    ./run_docker.sh

**Next: [[Interacting with the demo]]**
