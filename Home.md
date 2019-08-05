# Getting Started
This codebase is a demonstration of how to use a remote software agent to witness arbitrary data and provide the proof to a third party who will proxy that information to the Ethereum blockchain. This example uses data collected from internet connectivity nodes. 

These nodes record the up/down bandwidth of a device and compute a merkle-proof from the data, similar to the original Bitcoin client. The proof is signed by an ```libsecp256k1 private key and the signature, data and proof is sent to a web server. The server is able to verify:

1) The data computes the merkle proof
2) The signature of the data matches the address for the private key/device.

The server may then make the data, signature and proof public. The provided Ethereum smart contract uses the same verification function to validate the signature address. Any person in the world may re-compute the proof and validate the data on the Ethereum chain.

