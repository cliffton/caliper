# Caliper fork: smart-contract performance on a bare-metal Hyperledger Fabric cluster

> **This is a fork of [Hyperledger Caliper](https://github.com/hyperledger-caliper/caliper)
> used for my RIT MS Computer Science capstone, *Smart Contracts on Permissioned and
> Permissionless Blockchain Networks* (summer 2019, advisor Dr. Peizhao Hu).**
> Poster: [`capstone/poster.pdf`](capstone/poster.pdf). The original Caliper README follows below.

## What I did

My capstone compared how smart contracts are built and run on Hyperledger Fabric and Ethereum,
looked at where Fabric chaincode goes wrong, and measured how chaincode design affects throughput.

- **Fabric vs Ethereum:** contract lifecycle, execution engine (Docker vs EVM), ledger, consensus
  (Kafka ordering vs proof of work) and communication (gossip vs DevP2P).
- **Nondeterminism in chaincode:** Fabric lets you write chaincode in general-purpose languages,
  which lets nondeterminism in (global variables, random numbers, system timestamps, external web
  services and libraries, system commands). The poster sketches a checker for Go chaincode that
  walks the syntax tree, then checks imported packages and global variables. That part is on the
  poster only, not in this repo.
- **Performance experiments**, run with this fork on a bare-metal Fabric 1.4 network with a Kafka
  ordering service (below).

### Result: storing deltas instead of a single key

When many transactions update the same asset, Fabric's validation phase (MVCC) rejects every
transaction whose read set was changed by an earlier one in the same block. So the naive
"read balance, add, write balance" pattern collapses under load. Writing each change as its own
key (a delta) avoids the read entirely, so nothing conflicts:

```
Naive:      balance = getState(account); balance += amount; putState(account, balance)
Optimized:  putState(account-key, {+, amount})
```

In the benchmark this is reduced to its simplest form: `conflict()` reads and increments one key, and
`delta()` writes a unit increment under a fresh random key.

Measured throughput (transactions/s) at each send rate:

| Send rate (tx/s) | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 |
|---|---|---|---|---|---|---|---|---|---|---|
| Naive | 1.7 | 1.8 | 1.9 | 0.9 | 0.2 | 0.1 | ~0 | ~0 | ~0 | ~0 |
| Delta | 9.9 | 19.8 | 29.7 | 38.8 | **41.2** | 11.7 | 3.9 | 4.7 | 0.8 | 0.9 |

The delta chaincode kept pace with the send rate up to about 40 tx/s and peaked at 41.2 tx/s at a
50 tx/s send rate. Above that its throughput also collapsed. The naive one never got above 2 tx/s.

The absolute numbers are low because the nodes were small single-board computers (the scripts log
in as `atomicpi`, the default user on Atomic Pi boards). The comparison between the two chaincodes
is the result; the throughput figures say nothing about Fabric on server hardware.

### The testbed

The cluster was set up in Prof. Hu's lab together with a classmate, who used it for a separate
capstone on consensus performance. Fabric ran natively (no Docker), one component per machine:

| Hosts | Role |
|---|---|
| 3 | ZooKeeper ensemble |
| 4 | Kafka brokers |
| 2 | Orderers, each co-located with its organization's CA |
| 2 | Peers (`peer0.org1`, `peer0.org2`) |
| 1 | Caliper client that drives load and collects metrics |

## What I added to Caliper

**1. Workloads.**
- **Naive vs delta chaincode** ([`contract/fabric/delta/`](packages/caliper-samples/src/contract/fabric/delta)):
  `conflict()` does a read-modify-write on one key, and `delta()` writes a new key per transaction.
  [`benchmark/delta/config.yaml`](packages/caliper-samples/benchmark/delta/config.yaml) runs one round
  of each at a fixed rate; the 10–100 tx/s sweep above was run by changing `tps` between runs (callbacks [`conflict.js`](packages/caliper-samples/benchmark/delta/conflict.js) and
  [`delta.js`](packages/caliper-samples/benchmark/delta/delta.js)). This is the experiment above.
- **CPU-bound chaincode** ([Node](packages/caliper-samples/src/contract/fabric/cpu/node/cpu.js),
  [Go](packages/caliper-samples/src/contract/fabric/cpu/go/simpletest.go)): each transaction
  prime-factors a 100-digit number many times over, so the cost is in endorsement compute rather
  than ledger I/O. Benchmarks in [`benchmark/cpu/`](packages/caliper-samples/benchmark/cpu)
  (fixed rate, linear ramp and long-running rounds). No results from this workload are reported here.

**2. Remote, per-node resource monitoring.** Caliper could only watch local Docker containers or
local processes, which is useless when every component runs on a different machine.
- [`capstone/processMonitor.py`](capstone/processMonitor.py): a small Flask agent run on each node.
  It samples the Fabric process with `psutil` and serves CPU % and memory % at `/stats`.
- [`monitor-remote.js`](packages/caliper-core/lib/monitor/monitor-remote.js): a new monitor type in
  Caliper core that polls those agents during a run, so the HTML report includes resource use for
  every peer and orderer. Enable it with `monitor.type: remote` and a list of node URLs (see
  [`benchmark/cpu/config.yaml`](packages/caliper-samples/benchmark/cpu/config.yaml)).

**3. Cluster automation** in [`capstone/`](capstone):
- `launchZookeeper.sh`, `launchKafka.sh`, `launchCA.sh`, `launchOrderer.sh`, `launchPeer.sh`
  start each component natively on its host.
- `restartNetwork.sh` pulls the latest code on every node over SSH, tears the network down
  (`killAll.sh`, `kill/`) and brings it back up in dependency order.
- `blockSize.sh` regenerates the genesis block and channel config (`configtxgen`) so the network
  can be restarted with a different block size.
- `launchClient.sh` runs a benchmark from the client node.
- `hosts` maps the Fabric hostnames to the cluster's IPs.

The Fabric network definition for this topology is in
[`network/fabric-v1.4/kafka/`](packages/caliper-samples/network/fabric-v1.4/kafka).

## Running it

This was built for one specific lab cluster: hosts `10.10.10.166`–`177`, a fixed user account,
Fabric 1.4 and Node 8/10. Treat it as a reference, not a turnkey setup. To reproduce it:

1. Edit `capstone/hosts` and the IP ranges in `restartNetwork.sh` / `killAll.sh` for your machines,
   and copy `hosts` into `/etc/hosts` on every node.
2. On each node, start the agent next to its Fabric process:
   `python3 capstone/processMonitor.py 9001 <fabric-pid>`.
3. From the control machine: `cd capstone && ./restartNetwork.sh`.
4. On the client node: `./launchClient.sh kafka create` for the first run (creates the channel),
   then `./launchClient.sh kafka`. The script always runs `benchmark/simple/config.yaml`; to run the
   delta or CPU workloads, change the `-c` path on its last line. Reports are written to
   `/home/atomicpi/reports/`, a path hard-coded in `packages/caliper-core/lib/caliper-flow.js`.

## Branches

- **`cpu`** (default): the final state of the project.
- `master`, `cpu-bckup`, `blocksize`, `capstone`: earlier snapshots from the same work.

---

## Hyperledger Caliper

Welcome to the Hyperledger Caliper project. Caliper is a blockchain performance benchmark framework, which allows users to test different blockchain solutions with predefined use cases, and get a set of performance test results.

Currently supported blockchain solutions:
* [fabric v1.0+](https://github.com/hyperledger/fabric), the lastest version that has been verified is v1.1.0
* [sawtooth 1.0+](https://github.com/hyperledger/sawtooth-core)
* [Iroha 1.0 beta-3](https://github.com/hyperledger/iroha)
* [Burrow 1.0](https://github.com/hyperledger/burrow)

[Hyperledger Composer](https://github.com/hyperledger/composer) is also supported.

Currently supported performance indicators:
* Success rate
* Transaction/Read throughput
* Transaction/Read latency(minimum, maximum, average, percentile)
* Resource consumption (CPU, Memory, Network IO,...)

See contact [performance and scale workgroup](https://chat.hyperledger.org/channel/performance-and-scale-wg) to find out the definitions and corresponding measurement methods.  

For more information on using Caliper please consult the [documentation site](https://hyperledger.github.io/caliper/)

## Pre-requisites

Make sure following tools are installed:
* NodeJS 8 (LTS), 9, or 10 (LTS) *we do not support higher versions as the dependancy chain does not permit this*
* node-gyp
* Docker
* Docker-compose

## Building Caliper
Caliper is split into pacakges that are managed by Lerna, a tool for managing JavaScript projects with multiple packages. To build Caliper, it is necessary to first pull the required base dependancies, and then bootstrap the Caliper project. Note that if you modify base code, it is necessary to rebuild the project

* Run `npm install` in Caliper root folder to install base dependencies locally
* Run `npm run repoclean` in Caliper root folder to ensure that all the packages are clean
* Run `npm run bootstrap` to bootstrap the packages in the Caliper repository. This will install all package dependancies and link any cross dependancies. It will take some time to finish installation. If it is interrupted by ctrl+c, please recover the file package.json first and then run `npm run bootstrap` again.

Do not run any of the above commands with `sudo`, as it will cause the bootstrap process to fail

## How to contact us

If you have any issues using Caliper that the documentation does not help you solve, please reach out to us through the following methods:
* [RocketChat](https://chat.hyperledger.org/channel/caliper) Please feel free to contact us on Rocket Chat (instant messaging). We monitor that channel as close as possible, but even if you don't have a problem that needs resolving, why not jump on and say hi ... we'd love to hear from you about your experiences and any new features you think we should work on.
* [Issues](https://github.com/hyperledger/caliper/issues) Feel free to raise an issue if you are facing a Caliper related problem

Caliper interacts with multiple blockchain technologies and consequently it *might* be an issue with the underlying blockchain technology being interacted with. You can seek specific help on these technologies within the following Rocket Chat channels:
* [Hypereledger Burrow](https://chat.hyperledger.org/channel/burrow)
* [Hyperledger Composer](https://chat.hyperledger.org/channel/composer)
* [Hyperledger Fabric](https://chat.hyperledger.org/channel/fabric)
* [Hyperledger Iroha](https://chat.hyperledger.org/channel/iroha)
* [Hyperledger Sawtooth](https://chat.hyperledger.org/channel/sawtooth)

## How to contribute

We welcome contributions to the Caliper code base. Please see [Contributing](/CONTRIBUTING.md) for more information.

## License
Hyperledger Project source code files are made available under the Apache License, Version 2.0 (Apache-2.0), located in the [LICENSE](LICENSE) file. Hyperledger Project documentation files are made available under the Creative Commons Attribution 4.0 International License (CC-BY-4.0), available at http://creativecommons.org/licenses/by/4.0/.
