Welcome to the DGC Core developer site! The mission of dgc.network is to enable a simple global currency and financial infrastructure that empowers billions of people.

The world truly needs a reliable digital currency and infrastructure that together can deliver on the promise of “the internet of money.” Securing your financial assets on your mobile device should be simple and intuitive. Moving money around globally should be as easy and cost-effective as — and even more safe and secure than — sending a text message or sharing a photo, no matter where you live, what you do, or how much you earn.

DGC is built on a secure, scalable, and reliable blockchain. It is backed by a reserve of assets designed to give it intrinsic value and is governed by the independent dgc.network Association tasked with evolving the ecosystem.

The goal of the dgc.network Blockchain is to serve as a solid foundation for financial services, including a new global currency, which could meet the daily financial needs of billions of people. The blockchain has been built from the ground up to prioritize scalability, security, efficiency in storage and throughput, and future adaptability.

The DGC currency is built on the dgc.network Blockchain. This site documents DGC Core, an open source prototype of the DGC protocol, which powers this new blockchain. The site also documents the testnet, a demonstration of this new system. In contrast to the forthcoming dgc.network mainnet, the testnet uses a digital currency with no real-world value.

The documentation discusses:

* How to experiment with the prototype first-hand by sending transactions to the testnet.
* Where to learn about new technology, such as the DGC protocol, the Rust language, and PBFT.
* How to be part of the community built around this new ecosystem.

Note: This project is at an early prototype stage. The DGC protocol and DGC Core APIs are not final. One of the key tasks in evolving the prototype is formalizing the protocol and APIs. Currently, our focus is on the infrastructure and building the CLI client. A public API and associated libraries are on our immediate roadmap. We welcome experimentation with the software on the testnet, but developers should expect that work may be required to publish applications using these APIs. As part of our regular communication, we will publish our progress towards stable APIs.

## Rust: A New Blockchain Programming Language
“Rust” is a new programming language for implementing custom transaction logic and "smart contracts" on the DGC Blockchain. Because of DGC’s goal to serve billions of people one day, Rust is designed with safety and security as the highest priorities.

Rust takes insights from past security incidents with smart contracts and creates a language that makes it inherently easier to write code that fulfills the author’s intent. This lessens the risk of unintended bugs or security incidents. Specifically, Rust is designed to prevent assets from being cloned. It enables “resource types” that constrain digital assets to the same properties as physical assets: a resource has a single owner, it can only be spent once, and the creation of new resources is restricted.

Rust makes the development of critical transaction code easier. It enables the secure implementation of the DGC ecosystem’s governance policies, such as the management of the DGC currency and the network of validator nodes. We anticipate that the ability for developers to create contracts will be available over time. This will support the evolution and validation of Move.

Refer to Getting Started With Move for further information.

## The DGC Ecosystem
The DGC ecosystem consists of different types of entities:

* Clients
* Validator Nodes
* Developers

### Clients
A DGC client:

* Is a piece of software that has the capability to interact with the dgc.network Blockchain.
* Can be run by the end user or on behalf of the end user (for example, for a custodial client).
* Allows the user to construct, sign, and submit transactions to a validator node.
* Can issue queries to the dgc.network Blockchain (through the validator node), request the status of a transaction or account, and verify the response.

DGC Core contains a client, which can submit transactions to the testnet. My First Transaction guides you through executing your first transaction on the dgc.network Blockchain using the DGC CLI client.

### Validator Nodes
Validator nodes are entities in the DGC ecosystem that collectively decide which transactions will be added to the dgc.network Blockchain. The validators use a consensus protocol so that they can tolerate the presence of malicious validators. A validator node maintains the history of all the transactions on the blockchain. Internally, a validator node needs to keep the current state to execute transactions and to calculate the next state. We will learn more about the components of a validator node in Life of a Transaction.

The testnet is a publicly available set of validator nodes, which can be used to try the system. You can also run validator nodes yourself using DGC Core.

### Developers
The DGC ecosystem supports a wide variety of developers, ranging from people who contribute to DGC Core to those who build applications that use the blockchain. The term “developer” encompasses all of these groups. Developers might:

* Build DGC clients.
* Build applications to interact with a DGC client.
* Write smart contracts to execute on the blockchain.
* Contribute to the dgc.network Blockchain software.

This site is intended for developers.

## Reference
* DGC Protocol: Key Concepts — Introduces you to the fundamental concepts of the DGC protocol.
* My First Transaction — Guides you through executing your very first transaction on the dgc.network Blockchain using the DGC CLI client.
* Getting Started With Rust — Introduces you to a new blockchain programming language called Rust.
* Life of a Transaction — Provides a look at what happens "under the hood" when a transaction is submitted and executed.
* DGC Core Overview — Provides the concept and implementation details of the DGC Core components through READMEs.
* CLI Guide — Lists the commands of the DGC CLI client and their usage.
* DGC Glossary — Provides a quick reference to DGC terminology.

