### IMPORTANT: Ensure you have run through [[Installing Prerequisites]] before continuing!

The following instructions assume the reader to be running either Linux, or OSX, and have a good knowledge of running commands in a terminal. A Windows guide will be made available in due course.

First things first: Open a terminal! (We recommend [Terminator](https://gnometerminator.blogspot.com/p/introduction.html) for Linux, since it allows multiple terminal windows in individual panes within the same window - you'll need at least two or three terminals open)

## Docker Containers Overview

The Haiku Node Prototype spawns several Docker containers to simulate different UApp servers within the Unification ecosystem, along with a self-contained blockchain. The following Docker containers are created:

1. ipfs: A single container to house the IPFS Node
2. nodeosd: the Blockchain
3. keosd: contains/controls the users' and apps' wallets
4. haiku-appN: x3, for each of the three demo UApps
    1. haiku-app1: UApp1 - a Fitness app and data producer
    2. haiku-app2: UApp2 - an Imaging app and data producer
    3. haiku-app3: UApp3 - A data consumer app, requesting data from #1 and #2
5. babel: a container which simulates a user and their BABEL Wallet App (in addition to the Mother app)
6. systemtest: used to initialise and test the composition, populate the environment with demo data etc.

### Build and bring up the Docker Composition

First, we need to create a `HAIKU_ROOT` ENV variable, which is used by the Docker composition to copy some of the demo files over, so from the project root (`your/download/dir/haiku-node-prototype`), run:

    export HAIKU_ROOT=$(pwd)

Next, again from the project root (`your/download/dir/haiku-node-prototype`), simply run:

    make

The first time `make` is run, depending on your PC specifications, could take anywhere from 5 - 30 minutes, since it needs to configure each container (download, build/compile and install the Haiku Node's dependencies etc. within the containers), so you may want to take this opportunity to make a brew. Each subsequent `make`, however, should only take a few seconds (assuming, of course, that you don't delete/prune the docker containers, in which case, it'll take a long time again).

If, for some reason, the `make` command fails the first time, try running it a second time. Sometimes, due to for example CPU/RAM resources running out, a compiler may exit with a cryptic error. However, since much of what it has already compiled is cached, often running `make` a second time will allow it to resume form whee it failed, and complete successfully.

Once the `make` command has finished, you're ready to bring the composition up (again, from the project root), and begin interacting with it:

    docker-compose --file Docker/docker-compose.yml up

This will take around 90 seconds or so (or somewhere around the **175th** block). It will initialise the demo system, spawn the Docker containers, populate the databases, generate the necessary blockchain accounts, wallets, UND Tokens, deploy the Smart Contracts, copy demo files, et cetera, et cetera, and so on and so forth... and finally run some unit tests to ensure it's all copied over, and configured correctly.

_**Keep watching the console...!**_ Once you see the following message, you'll be able to interact with the demo:

```
==============================================
= HAIKU NODE PROTOTYPE INITIALISED AND READY =
= ------------------------------------------ =
= You can now interact with the demo         =
= system. Read the wiki for more details     =
= on how to interact with the demo           =
==============================================
```

This should appear around the time **block #175** is produced. Waiting isn't particularly exciting, but it's **_really_** important to wait for the system to be fully configured - it's not going to work very well, for example, if the required Smart Contracts haven't yet been deployed.

Hopefully, you should see continuously scrolling messages after the `HAIKU NODE PROTOTYPE INITIALISED AND READY` message. This just means that the `nodeosd` container, which is running the self-contained blockchain, is successfully producing new blocks (every 500ms).

### Bringing the system down

At any time, you can bring down the system with <kbd>Ctrl</kbd> + <kbd>C</kbd>

### Subsequent running

After you have initialised the system with the above commands once, it's a good idea to remove orphans prior to bringing the system up again:

    docker-compose --file Docker/docker-compose.yml down --remove-orphans

There is a simple `bash` script included with the demo (in the project root) to cleanly initialise the system, which does _all_ of the above (except waiting) for you:

    ./run_docker.sh

**Note:** The blockchain data (Smart Contracts, UND balances etc.) is _not_ persistent between Docker Composition sessions. Each time you run the demo, a new blockchain is "created", and populated based on the demo configuration files.

### Cleaning up Docker Images and Volumes

Multiple runs of the Demo system may result in a build up of cached Docker volumes and images. These can be cleaned up with the following commands:

    docker volume ls -qf dangling=true | xargs -r docker volume rm

and:

    docker image prune


**Next: [[Interacting with the demo]]**
