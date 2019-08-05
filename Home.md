# Getting Started
This codebase is a demonstration of how to use a remote software agent to witness arbitrary data and provide the proof to a third party who will proxy that information to the Ethereum blockchain. This example uses data collected from internet connectivity nodes. 

These nodes record the up/down bandwidth of a device and compute a merkle-proof from the data, similar to the original Bitcoin client. The proof is signed by an `libsecp256k1` private key and the signature, data and proof is sent to a web server. The server is able to verify:

1) The data computes the merkle proof
2) The signature of the data matches the address for the private key/device.

The server may then make the data, signature and proof public. The provided Ethereum smart contract uses the same verification function to validate the signature address. Any person in the world may re-compute the proof and validate the data on the Ethereum chain.

## Prerequisites
1) Node 8+
2) Postgresql installed

Create a new postgres user named 'readonly' and create an environmental variable DBPASS and set it equal to the user password.

## Installation

In the project root
```
$ npm install
$ cd client 
$ npm install
```

## Start the server

Ensure the DBPASS env variable has been set.

```
$ node index.js
Listening :4000
```

## Start the client

Ensure you are in the ```client``` folder

```
$ npm run start
```

This will launch a react app to visualize the node data. 

# The Signing Agent
In the ```signer``` directory is the crypto portion. A command line demonstration is prepared in the CLI folder.

With the server running, cd to the CLI folder
```
$ node index.js
Client started with address: b01a1231cc84dd50027adebb96f38476dd27af88
Connect> 
```
The Connect command prompt will open. 
```
Connect> ?

  Invalid Command. Showing Help:

  Commands:

    help [command...]     Provides help for a given command.
    exit                  Exits application.
    foo                   Outputs "bar".
    create <name>         Creates a new dataset
    add <dataset> <data>  Add data to a dataset
    root <dataset>        Computes the root for the data
    send <dataset>        Sends dataset to the server
```

```
Connect> create testset
Created dataset: testset

Connect> add testset data1
Added data1 to testset
Connect> add testset data2
Added data2 to testset
Connect> add testset data3
Added data3 to testset
Connect> add testset data4
Added data4 to testset
```

This tool is useful for manual testing or demonstration. The agent creates a new dataset, it organizes it into a merkle tree (linked list) and can compute the merkle root:

```
Connect> root testset
6c5392a0cc4faecec703bfd2af177f294fa9258140e42eb8758100265d95fbbc
```

It can then transmite the data, signature and hash to the server:

```
Connect> send testset
Merkle Root sent: 
    Dataset: testset
    Merkle Root: 6c5392a0cc4faecec703bfd2af177f294fa9258140e42eb8758100265d95fbbc
    SHA3: f5554a1f7db31fe5961838e16269b072fe375685ac08ccb6f6a573a1fd03ed82
    Public key: 0ca1647da6c00c0c904d04c1b667e846e981f409e0ad1fd9c3d9e8ddecd99c7ddfde784d69f2c956edc43bb70b243de470afdcd9a2b80c17d27f9bd24ff58310
    Address: b01a1231cc84dd50027adebb96f38476dd27af88
    r: 36d970017c1707fd576847cfc2c79ef8b3dd38fa4545c0bb1260c9061007ea2b
    s: 6e5bf1d5643b0af0aa2c20948c5b5b5b5337cb800385cb4f0642879952676310
    v: 27
    
Success
```

In the server terminal:
```
Listening :4000

Merkle Root received: 
      Merkle Root: 6c5392a0cc4faecec703bfd2af177f294fa9258140e42eb8758100265d95fbbc
      SHA3: f5554a1f7db31fe5961838e16269b072fe375685ac08ccb6f6a573a1fd03ed82
      Public Key: 0ca1647da6c00c0c904d04c1b667e846e981f409e0ad1fd9c3d9e8ddecd99c7ddfde784d69f2c956edc43bb70b243de470afdcd9a2b80c17d27f9bd24ff58310
      Address: b01a1231cc84dd50027adebb96f38476dd27af88

```


# Testing
```
$ npm run test
```
Will cover the unit tests for the signing agent. 
```
$ npm run coverage
```
Will produce the Istanbul coverage report.
