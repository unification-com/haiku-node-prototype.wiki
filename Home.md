# Haiku Node Prototype
## Introduction
Welcome to the Haiku Node Prototype Wiki. Here, you'll find some details on how to download and play with the Prototype.

**Please note:** This is a Prototype/Proof of Concept, and is not the final, C++ production code. The prototype has been written in Python to enable the rapid development and testing of new features and concepts, and to refine the Unification Haiku Node specification. The EOS Smart Contracts implemented by the prototype have, however, been written in C++.

## Wiki Contents

1. [[Installing Prerequisites]] (do this first!)
2. [[Getting Started - Initialising the Demo System]]
3. [[Interacting with the demo]]
4. [[Full Demo Scenario]]
5. [[Modifying demo_config.json]] (Advanced usage)

## TL;DR

Clone the repo:

    git clone https://github.com/unification-com/haiku-node-prototype --recurse-submodules

Install Docker, Docker Compose, and bring up the system:

    cd haiku-node-prototype
    
    make
    export HAIKU_ROOT=$(pwd)
    docker-compose --file Docker/docker-compose.yml up

Then read [[Interacting with the demo]]