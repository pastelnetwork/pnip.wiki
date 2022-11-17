<pre>
PNIP: 0001
Title: SuperNode's Pastel ID Registration
Author: Andrey Kobrin <andrey@pastel.network>
Comments-Summary: No comments yet.
Comments-URI: https://github.com/pastelnetwork/pnip.wiki/Comments:PNIP-0001
Status: Draft
Type: Informational
Created: 2022-11-16
</pre>

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Abstract](#abstract)
- [Motivation](#motivation)
- [Specification](#specification)

## Abstract

This PNIP describes a new requirement for SuperNodes to have registered Pastel ID.

## Motivation

SuperNodes (SN) are validator servers backed by staked collateral held in PSL.
They participate in a NFT and NFT Collections Registration & Activation, OpenAPI Sense & Cascade Requests.
Registration tickets are signed by creator and sent to three top active SuperNodes for signing.
SuperNodes are signing tickets using a private keys associated with their registered Pastel IDs.
These signatures can be verified by any node with the SuperNode's Pastel ID as a public key.
If Pastel ID is not registered - SuperNode can't be used for signing and therefore can't receive rewards.

## Specification

Staked collateral is held in a SuperNode in a single UTXO.
Collateral transaction hash and outpoint index are used as a unique identifier for the SuperNode - collateral id.
Collateral id (txid+index) is also used as a key when registering SuperNode's Pastel ID.
To be included into active-set and thus participate in a ticket signing - SuperNode should be in ENABLED status.
Requirement for SuperNode to have registered Pastel ID is essential for proper functioning.
SuperNode will stay in PRE_ENABLED status if:

- its Pastel ID is not defined
- it does not have private key corresponding to the SN's Pastel ID, this private key is stored in secure container locally on SN
- its Pastel ID is not registered.

Other nodes can find SN's Pastel ID by Pastel ID Registration ticket lookup with SN's collateral id as a key.
Each node maintains its own individual SuperNode list.
SuperNode announces its presence to the network using special "masternode broadcast/announcement" P2P message ("mnb").
This sets SN to a PRE_ENABLED status in the list maintained by each node. SuperNodes then regularly broadcast ping
messages to keep its ENABLED status.
New validations were added while processing "mnb" message:

- SN's Pastel ID found by looking up Pastel ID Registration Ticket with SN's collateral id as a key
- if Pastel ID could not be found - SN stays in PRE_ENABLED state

SuperNodes are activated using "masternode start-alias" command with the configuration stored in masternode.conf file.
Because SN's Pastel ID can be found from the blockchain - the corresponding option "extKey" is not required anymore in masternode.conf and can be removed.

SuperNode should perform the following steps to achieve ENABLED state:

- generate new Pastel t-address (collateral address)
- send 5,000,000.00 PSL to this collateral address, this payment transaction will define collateral id - collateral outpoint txid (transaction hash) + index
- generate new Pastel ID, saving private key to the secure container locally
- generate new masternode private key using "masternode genkey" RPC API
- start in masternode mode with "-masternode" and "-masternodeprivkey" options.
- create configuration file - masternode.conf
- use "masternode start-alias" RPC API to start masternode activation
- register generated Pastel ID using "tickets register mnid" RPC API

List of possible local states of the masternode:

|State|Description|
| --- | --- |
| INITIAL | Initial local state of the masternode |
| SYNC_IN_PROCESS | Blockchain is not synchronized yet |
| INPUT_TOO_NEW | Need at least 15 confirmations for the collateral transaction |
| NOT_CAPABLE | MasterNode validation failed - not capable MasterNode |
| NEED_MNID | MasterNode needs to register Pastel ID (mnid) |
| STARTED | MasterNode successfully started |

Introduced new MasterNode local state - NEED_MNID.
In this state MasterNode is allowed to register Pastel ID.

"masternode start-alias|start-all" RPC API was changed to return an additional "message": "Masternode's Pastel ID is not registered" in case Pastel ID for this MasterNode is not registered yet.