### Modifying `demo_config.json`

### Regenerating Static Resources

Often, when the contents of `demo_config.json` is modified, the lookup
databases used internally by each app need to be regenerated, and copied 
over to the app Docker containers. The simplest way to do this is:

Bring the composition up and open a bash process in the `systemtest`
container:

    docker exec -it systemtest /bin/bash

Regenerate the lookup tables:

    python create_lookups.py

This should have deleted the current ones, and created new ones.

On the host machine, in the root of the repo, download the lookup
databases:

    docker cp systemtest:/haiku/test/data/lookups/app1.unification_lookup.db test/data/lookups/app1.unification_lookup.db
    docker cp systemtest:/haiku/test/data/lookups/app2.unification_lookup.db test/data/lookups/app2.unification_lookup.db
    docker cp systemtest:/haiku/test/data/lookups/app3.unification_lookup.db test/data/lookups/app3.unification_lookup.db
