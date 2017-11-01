Testing strategy

* Unit tests - goal: verify liveness and corner case testing
    * Python level function tests
    * CXMate level function tests

* Integration tests - goal1: verify liveness and plausibility for biological clients, goal2: plausibility test for bug fixes or replacement of underlying service in the future
    * Should succeed
        * A sparse network
        * A dense network
        * A complete network
        * A large ( > 1 million edges) network
        * A small ( > 100 edges) network
        * Cytoscape sample networks
        * Network with no edges
        * Networks starting with heat on one node
        * Networks with starting heat on all nodes
        * Networks with starting heat on half of all nodes
        * Real networks from NDEx

    * Should fail
        * Network without any heat
        * Network without any nodes

