## Indexing a Blockchain 

### Step 1

Create a network definition file and test it for the chain that is to be indexed. Clone the ingestor repo and create the network definition file for the chain in that repo.

Clone the ingestor repo:

```
git clone https://github.com/covalenthq/ingestor.git
```

### Step 2

Gather information on whether we need to deploy a Virtual machine to sync the blockchain data.

   * If yes, create deploy a vm using the terraform template-ansible (https://github.com/covalenthq/cluster-infra/tree/master/templates) with the provided requirements (memory, storage, cpu)
   * If no, utilize a public RPC and do a preflight check to see if we can index the blockchain by default.(If we are unable to index the blockchain we create a patch for the ingestor).

### Step 3

Utilizing a public RPC(in this scenario) and an ingestor to ingest and sync the blockchain data into the postgresql database.




## Getting Started

## Setup

### Build environment setup (macOS) 

Install Elixir:

```
$ brew install elixir
```

Install a Rust toolchain, for building Rust-based native dependencies:

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Install a local PostgreSQL server:e

```
brew install postgresql
brew services start 
```

Install the Covalent fork of the PostgreSQL PGMP extension, and restart your PostgreSQL server:

```
brew install gmp pkg-config

git clone -b covalent https://github.com/tsutsu/pgmp
cd pgmp
make
make install
brew services restart postgresql
```

Install Postico (a postgresql client tool for Mac):

```
https://mac.filehorse.com/download-postico/
```


### OS environment variable setup

Set OS environment variables on the command-line:

1) Find the path to .bash_profile and open using a text editor

```
~/.bash-profile
nano .bash_profile
```

2) Use export command to add new environment variables

```
export[variable_name] = [variable_value]
```

* In this process, the following env variables have been set (change the variable_value as required):
  
```
export DATABASE_URL=postgresql://localhost:5432/blockchains	
export JOBS=streaming_blocks
export NODE_ETHEREUM_KOVAN=<public RPC>
export NETWORKS=EthereumKovan
export EthereumMainnet_max_concurrency=4
export EthereumMainnet_chunk_size=100
export MIX_ENV=dev
```

3) Execute the new .bash_profile by using:
   
```
source ~/.bash-profile
```

## Building

Clone the ingestor repo (If you have not yet cloned it as instructed in step 1):

```
git clone https://github.com/covalenthq/ingestor.git
```

Change directory to the ingestor:

```
cd ingestor
```

Retrieve/update dependencies:

```
mix deps.get
```

Compile project and all dependencies:

```
mix compile
```


## Running

### blockchains database setup

Before first run, you must initialize your local blockchains database.

Create the database:

```
mix ecto.create
```


Run the project-specific migrations:

```
mix ecto.migrate
```

### Interactive Development

To work with the Ingestor interactively using a Read-Eval-Print Loop (REPL):

```
iex -S mix
```

### Server mode

To run the Ingestor in standalone server mode:

```
mix server
```

To run the Ingestor with jobs enabled (where database name is blockchain, Schema name is streaming and the table name is blocks):

```
mix server --streaming-blocks
```

## Check for the blockchain data in the database

login to postico and check in the table if the blockchain data is syncing
(where database name is blockchain, Schema name is streaming and the table name is blocks).


