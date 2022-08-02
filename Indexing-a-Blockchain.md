## Indexing a Blockchain 

### Step 1

Create a network definition file and test it for the chain that is to be indexed. Leverage the ingestor repo for sample files and create the network definition file for the chain in that repo.


### Step 2

Gather information on whether we need to deploy a Virtual machine to sync the blockchain data.

   * If yes, create deploy a vm using the terraform template with the provided requirements (memory, storage, cpu)
   * If no, utilize a public RPC and do a preflight check to see if we can index the blockchain by default.(If we are unable to index the blockchain we create a patch for the ingestor).

### Step 3

Utilizing a public RPC and an ingestor to ingest and sync the data into the postgresql database

### Getting Started

### Setup/Pre-requisites

Build environment setup (macOS)
