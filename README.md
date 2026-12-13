## Who-Offers-Permissioned-EVM-Networks-For-Banks-

![First image](./first.webp)

Banks and other financial institutions can build or join permissioned EVM networks using infrastructure from Hyperledger Besu, ZKsync Prividium, Polygon CDK, and Rayls. These approaches differ in how they control participation, deploy infrastructure, protect transaction data, connect to public blockchains, and provide authorised access for oversight.

A permissioned EVM network combines Ethereum-compatible smart-contract execution with controlled membership. Instead of allowing anyone to participate, the network restricts access according to rules established by its operator or participating institutions. For banks, the important question is therefore not simply whether a platform supports EVM, but who operates the infrastructure, who can transact, who can see transaction information, and how regulators or auditors obtain access.

However , there is no single architecture that fits every institution. because a bank operating its own internal ledger has different requirements from a group of banks sharing a settlement network. This distinction matters when evaluating the platforms below.

# Key verified facts from this investigation

# Experiment 01:
A 1-wei native-value transaction succeeded on a local EVM development chain (chain ID 2017). It was included in block 8847, with receipt status 0x1 and 21,000 gas used. Transaction: 0xdc8b2e0d48ae6db0d4e6df2dd1fb433abd0af6346e6bb11eea0f9b563a2069ab.

# Experiment 02:
Participant A’s RPC returned the submitted transaction, while Participant B’s RPC did not. Both endpoints reported zero peers, and Participant B was approximately 16,515 blocks behind. The result was therefore inconclusive as evidence of transaction privacy.

# Experiment 03: 
The PRIVATE_NETWORK_OPERATOR role was granted and verified in the local Private Network Hub environment. Transaction: 0xfe3f8cd4d77dd601a99f7a36a2472f6f5ac63ce1fcc1e65606394e4233c6849d.

# Experiment 03:
Participant 12346 was changed from ACTIVE to INACTIVE and then back to ACTIVE. Both transactions returned successful receipts: 0xdbd838db3bbfdb97659b3d62633d5b47df2608d15c5d25aa47f2791a10254bd2 (block 6507) and 0xcb894dc83d06e0023f49e271fa456704cf7748fdc3521ed33a713679e93e527d (block 6511).

# Scope boundary: 
End-to-end cross-participant message delivery from Sovereign A through the Private Network Hub to Sovereign B was not completed or verified in this investigation.

## What Is a Permissioned EVM Network?

An EVM (Ethereum Virtual Machine) network executes smart contracts using Ethereum-compatible execution rules. Developers can use familiar Solidity contracts, Ethereum development tools, and widely used token standards such as ERC-20.

While a permissioned EVM network adds an access-control layer. The network operator, or an agreed governance body, determines which institutions or participants may join and what actions they may perform.

So in practice, permissioning can apply to several different activities:

>> Network membership: which institutions can connect to the network.

>> Transaction submission: which approved accounts can submit transactions.

>> Contract deployment: who can deploy or update smart contracts.

>> Data access: which participants can view transactions, balances, or contract state.

>> Governance: who can approve participants, manage permissions, and enforce network rules.

These controls are not interchangeable. A network can restrict who submits transactions while still exposing transaction data to a wider group of participants. Another network may keep transaction data off a public chain and enforce access restrictions through a controlled RPC interface.

For example, Hyperledger Besu’s private-network documentation describes permissioned networks that commonly use Proof of Authority consensus, including QBFT and IBFT 2.0. By contrast, ZKsync Prividium uses a private Validium architecture, with transaction data and state held off-chain and state updates anchored to Ethereum using zero-knowledge proofs.

The term permissioned EVM therefore describes a category of infrastructure, not one particular privacy model or consensus mechanism.

## What Should Banks Evaluate Before Choosing One ?

A bank should assess the network’s operating model and control boundaries before selecting a platform. EVM compatibility is useful, but it does not by itself establish confidentiality, regulatory suitability, or operational control

1. Infrastructure ownership and deployment
The institution should establish where the ledger, databases, validators, sequencers, and supporting services run. Some platforms allow an institution to operate infrastructure within its own environment; others use a shared network or operator-managed components. This affects data residency, operational responsibility, business continuity, and the institution’s dependence on external service providers.

2. Membership and governance
Banks should identify who approves participants, assigns roles, changes permissions, and can suspend or remove a member. They should also understand whether governance is controlled by one operator, shared among participants, or divided between institutional and network-level authorities. A permissioned network needs clearly defined decision-making responsibilities, not just a participant allowlist.

3. Transaction confidentiality and data visibility
A bank should ask exactly what each participant can see. This includes transaction payloads, balances, contract state, metadata, and records of cross-network activity. Permissioned membership does not automatically mean that transaction details are private between participants. The platform’s technical design must explain how data is stored, encrypted, disclosed, and made available to authorised parties.

4. Audit and regulatory access
The institution should determine how internal audit teams, external auditors, and regulators can inspect relevant activity. Access should be defined by role and scope, with a clear distinction between viewing transaction evidence and having unrestricted access to the entire ledger. The bank should also establish whether the operator or another privileged party can access information that ordinary participants cannot.

5. Interoperability and settlement
A network may need to exchange assets and instructions with other banks, payment systems, custodians, or public blockchain environments. Banks should assess how cross-network messages are authenticated, authorised, and settled. They should also examine failure handling: what happens when a participant’s node, relayer, validator, or external network becomes unavailable.

6. EVM compatibility and development
Compatibility should be assessed at the implementation level. Banks should verify support for the Solidity compiler versions, contract standards, JSON-RPC methods, development tools, and libraries their applications require. An EVM-compatible label does not guarantee that every Ethereum feature behaves identically across different execution environments.

7. Operational resilience and security
The institution should examine key management, access controls, software updates, monitoring, backup procedures, recovery, incident response, and the responsibilities of infrastructure operators. For consensus-based networks, validator governance and failure thresholds matter. For systems using sequencers or off-chain data availability, the institution should understand the corresponding operational and trust assumptions.

These questions provide a more useful basis for comparison than transaction speed or marketing claims alone.

## Which Companies and Projects Offer Permissioned EVM Infrastructure?

Several projects provide infrastructure that can support permissioned EVM environments. But they do not all offer the same product category: some provide a general-purpose blockchain client or development framework, while others provide a more integrated institutional network architecture.

# Hyperledger Besu

Hyperledger Besu is an open-source Ethereum client that supports private, permissioned blockchain networks. It is commonly used to build enterprise EVM environments where participating organisations control network access and validator membership. Besu supports Proof of Authority consensus mechanisms, including QBFT, as well as permissioning and a modular plugin framework. In a QBFT network, approved validators participate in block production and a supermajority is required to reach consensus. Besu is infrastructure software rather than a complete banking network product. An institution or solution provider must design and operate the surrounding governance, identity, privacy, application, and interoperability components. Consensys has been closely associated with Besu’s development and enterprise adoption. Besu itself is an open-source project, so it is important to distinguish the client software from commercial services and solutions built around it.

# ZKsync Prividium

ZKsync Prividium is designed for institutions that need a private, permissioned blockchain while retaining a connection to Ethereum. Prividium runs a private ZKsync Chain within an organisation’s infrastructure or cloud environment. Its architecture stores transaction data and state off-chain. State updates are accompanied by zero-knowledge proofs and state roots submitted to Ethereum. Its access-control design includes a Proxy RPC and a permissioning system. These components authenticate users and enforce permissions for actions such as contract deployment and contract-function calls. The documentation also describes selective disclosure for authorised auditors and regulators, while full RPC and explorer access remain restricted to operators and internal systems. Prividium is a licensed product; its documentation states that production deployments require a commercial agreement. Its approach is relevant to institutions seeking private execution with cryptographic verification anchored to Ethereum.

# Polygon CDK

Polygon Chain Development Kit (CDK) provides technology for building application-specific blockchain networks. Polygon’s institutional privacy announcement describes a configuration intended to let an institution operate a private chain while retaining access to broader on-chain infrastructure. In the May 2026 privacy-upgrade announcement, Polygon describes transaction data remaining within institution-operated infrastructure, with a cryptographic commitment and zero-knowledge proof settling to Ethereum. It also describes access controls that can be applied to RPC calls, contracts, and individual functions through an enterprise identity system. This approach is relevant to institutions that want to configure and operate a dedicated chain while connecting to external liquidity and interoperability infrastructure. The specific privacy and data-availability properties depend on the chosen configuration and deployment.

# Raylslabs

Rayls provides a coordinated set of EVM environments rather than a single permissioned chain. Its architecture distinguishes between Rayls Sovereign, Rayls Private Network, and Rayls Public Chain. Rayls Sovereign is a private EVM-compatible ledger operated by an individual institution. Rayls Private Network connects multiple Sovereign ledgers through a permissioned network. Rayls Public Chain is a separate permissionless environment. This distinction is important: Rayls Sovereign serves the individual institution’s internal ledger requirements, while Rayls Private Network provides the shared, permissioned environment for interaction between institutions. The two components address related but different operating needs. The architecture and operating roles are described in more detail below.

## How Do the Different Approaches Compare ?

![Second image](./secondimage.webp)

The comparison shows why these platforms should not be treated as identical alternatives. Besu provides a flexible EVM client from which organisations can build private networks. Prividium and Polygon CDK describe approaches that combine private execution with cryptographic anchoring to Ethereum. Rayls separates each institution’s ledger from the shared network used to coordinate activity between institutions. A bank evaluating these systems should therefore compare the complete deployment, not just the underlying chain. The relevant questions include who controls the infrastructure, what information is visible to each role, how external settlement works, and what operational responsibilities remain with the bank.

## How Does Rayls Approach Institutional EVM Infrastructure?

Rayls separates institutional blockchain activity into distinct environments, each with a different permission model. Its architecture is designed to let an institution operate its own ledger while participating in controlled transactions with other institutions.

# Rayls Sovereign: the institution’s own EVM ledger

Rayls Sovereign is a private, EVM-compatible blockchain installed and operated by an individual institution within its own environment. The institution uses its Sovereign ledger to execute internal transactions, hold tokenised balances, and run smart contracts. The ledger exposes an Ethereum JSON-RPC interface, allowing developers to use familiar EVM tooling and contract standards. The Sovereign architecture documentation describes a deployment with a ledger layer and an infrastructure layer. The ledger executes local transactions; supporting services manage cross-network messaging, cryptographic keys, and relayer state. This gives each institution a separate ledger and operational boundary. Sovereign on its own is not the same thing as a shared permissioned network between banks.

# Rayls Private Network: connecting institutions

Rayls Private Network connects multiple Rayls Sovereign ledgers through a shared Hyperledger Besu-based Private Network Hub. Each participating institution operates its own Sovereign chain, private relayer, and Cryptography Trust Suite (CTS). The Private Network operator runs the Hub and associated governance services. The Hub coordinates communication between participants. It maintains network registries and cross-chain messaging contracts, while institutions retain their own internal ledgers. A participant connects to the Hub rather than communicating directly with another participant’s Sovereign chain. The network is permissioned: the operator manages participant admission, roles, approved tokens, and contract templates. The technical architecture documentation describes these responsibilities and the components involved.

# Encryption, governance, and audit access

Rayls documents encrypted cross-chain message batches between participating Sovereign chains. Each institution’s relayer handles outgoing and incoming messages, while its CTS manages cryptographic key material used by the relayer.

An important consideration for institutional evaluation is the operator’s visibility into cross-chain traffic. The current Private Network technical architecture states that the operator’s governance services can decrypt and index cross-chain traffic using registered view-key material. The Auditor Explorer provides a web interface to information exposed through the governance API. It does not perform decryption itself and does not have a separate auditor key or built-in role-based access system. Access to the Explorer and its API must therefore be controlled through the operator’s deployment.

An auditor or regulator granted access can inspect the cross-chain information exposed by these services. This distinction matters: encryption protects messages in transit and limits visibility among ordinary participants, but the documented operator architecture includes privileged access to cross-network traffic. A bank should assess this trust and governance model when considering deployment.

## How the three Rayls environments fit together

Rayls describes three distinct environments: Sovereign, a private EVM ledger operated by one institution; Private Network, a permissioned network connecting multiple Sovereign ledgers; and Public Chain, a permissionless EVM environment for public-chain activity and access to broader on-chain markets. The Rayls architecture overview explains how these environments are designed to interoperate. An institution can maintain internal activity on its Sovereign ledger, exchange value or messages with approved institutions through a Private Network, and connect to public-chain infrastructure where its policies permit. The key architectural distinction is that Rayls does not require every institution to place its internal ledger on one shared chain. Instead, each institution operates its own Sovereign environment, while the permissioned Hub coordinates approved cross-institution activity. For banks, this model is relevant when the requirement is not merely to run an EVM-compatible private chain, but to maintain institutional ledger boundaries while participating in a governed network with other financial institutions.

## How Was Rayls Sovereign and Private Network IndependentlyInvestigated?

I investigated Rayls through three local experiments designed to test specific observable behaviours, rather than treating the published architecture as proof that every feature operates as described. The work was conducted in a local development environment and documented in a public repository.

The investigation was limited to three experiment areas: native-value EVM transaction execution, participant-specific transaction visibility, and participant permissioning in a local Private Network Hub (PNH) environment. All experiments used RPC queries, transaction submissions, contract reads, transaction receipts, logs, and recorded command outputs.

The evidence was separated into observed results, interpretation, and limitations. A successful transaction or state change was treated as evidence only for that tested operation. A missing response from an RPC endpoint was not automatically treated as proof of privacy. Likewise, a local Hub permissioning result was not treated as proof of end-to-end permission enforcement across multiple Sovereign participants.

# Repository: https://github.com/PeterHelmes/Independent-Verification-of-Rayls-Sovereign-and-Private-Network

The repository contains the experiment reports, final findings, methodology, JSON-RPC register, session records, and raw command evidence. The command archive preserves the recorded invocations and outputs, including setup errors and corrections.

## What Did the Three Independent Experiments Demonstrate?

Experiment 01 : Could a Native-Value Transaction Be Executed on the EVM Environment?
The first experiment demonstrated that a one-wei native-value transaction could be submitted and verified on a separate, one-validator local development chain.

The tested chain had chain ID 2017. It was a separate local development node, not the initial Axyl node. The transaction was included in block 8847 (0x228f), and the receipt returned status 0x1. Gas used was 21,000, with an effective gas price of one raw gas-price unit.

![Third image](./third%20image.webp)

The observed account-state changes were consistent with the transfer and gas charge. The experiment was completed for this native-value transfer scope only. It did not test Solidity contract deployment or contract interaction, multiple participants, permissioning, Hub or relayer behaviour, or Enygma.

Reproducibility record: the exact command invocations and terminal outputs are preserved in the repository’s raw command records CMD-040 through CMD-046. Setup issues and corrections are retained in the same evidence archive; this article does not reconstruct commands that were not available verbatim.

Experiment 02: What Did the Participant-Specific Transaction Visibility Test Reveal?
The second experiment showed that Participant A’s RPC returned a submitted transaction, receipt, and block, while Participant B’s RPC did not return the corresponding records at the time of observation.

![Fourth image](./fourth%20image.webp)

The RPC comparison did not establish that the two participant environments were mutually synchronised. Both endpoints returned eth_syncing=false, but both reported zero peers. Participant B was approximately 16,515 blocks behind Participant A at the comparison time. Participant B logs also showed consensus or execution lag, no peers subscribed to gossip, and isolated-node conditions.

There were setup and evidence-pairing issues. Command CMD-108 failed because port 8545 was already occupied. Deployment Batch 2 failed because PUBLIC_CHAIN_ID was not set. The intended participant and relayer topology was not demonstrated to be fully operational. CMD-109 and CMD-111 were missing, and CMD-110 had no matching script; these exceptions are documented in the command archive.

The result therefore does not prove that Rayls provides transaction privacy, and it does not prove that the architecture lacks privacy. Participant B’s missing RPC response could not be attributed confidently to a privacy mechanism because the participant topology and synchronisation state were not established.

Reproducibility record: the raw command archive covers CMD-101 through CMD-121, including the recorded errors, corrections, outputs, and pairing exceptions. The experiment was concluded at the available evidence boundary ,no further recovery, deployment, or synchronisation work was performed.

Experiment 03 : How Did Permissioning Behave in the Local Private Network Hub Environment?
The third experiment demonstrated role inspection, a successful role grant, authorization checks, and participant-status transitions in a local Private Network Hub environment.

The PNH endpoint was http://private-hub:3445 and returned chain ID 1337. The test inspected ParticipantStorageV1 and RaylsAccessManagerV1 through their proxy addresses, together with the DeploymentProxyRegistry.

![Fifth image](./fifth%20image.webp)

The participant query returned participant 12345 as ACTIVE with the ISSUER role, participant 12346 as ACTIVE with the ISSUER role, and participant 999 as INACTIVE. The inspected role identifiers were ADMIN_ROLE (0), PRIVATE_NETWORK_OPERATOR (15), NETWORK_AUDITOR (16), COMPLIANCE_OFFICER (17), and TOKEN_MANAGER (18). PRIVATE_NETWORK_OPERATOR was administered by ADMIN_ROLE; the latter three roles were administered by PRIVATE_NETWORK_OPERATOR.

The selector mappings for updateStatus(), addParticipants(), and updateRole() pointed to PRIVATE_NETWORK_OPERATOR. A registry audit reported 30 managed contracts and 86 live selector mappings, with 86 of 86 reported OK. It also returned an invalid-fragment warning for the baseStandard enum; the operational impact of that warning was not established.

An unauthorized static call from a dead address reverted with RaylsAccessManaged__Unauthorized(address). The admin static call succeeded, and the granted operator static call succeeded. A role-grant transaction was submitted and verified: Transaction hash: 0xfe3f8cd4d77dd601a99f7a36a2472f6f5ac63ce1fcc1e65606394e4233c6849d

The post-transaction read returned hasRole=true, with zero execution delay.

Participant 12346 was then changed from ACTIVE to INACTIVE and back to ACTIVE. Both transactions returned successful receipts, and subsequent state reads reflected the transitions.

![Sixth image](./sixth%20i%20age.webp)

The corresponding block hashes were 0xad0bdf0b74e8b7a4abb99522c18b2e5967f59b5f268c170d4a96b5bb101dfb2a for the INACTIVE transition and 0x8d5c698af81166723d845af9ee073ff12b6ec2682a3695520aedf3e17f5bed3e for the ACTIVE transition. The final participant state was ACTIVE.

Receipt inspection returned raw logs, but the supplied ABI did not decode the ParticipantStorageV1 proxy event. The event interpretation was therefore not established from that receipt inspection.

Reproducibility record: CMD-122 queried PNH roles and participant records; CMD-123 granted . PRIVATE_NETWORK_OPERATOR, CMD-124 submitted and verified the two participant-status transitions, CMD-125 inspected receipts and raw logs. The scripts below are the recorded command implementations. The PRIVATE_KEY value is supplied through the environment and is not embedded in the scripts.

## Recorded commands extracted from Experiment 03

# CMD-122 :Read-only role and participant inspection

docker run — rm — network rayls-axyl_default \

· e RPC_URL=http://private-hub:3445 \

· e PRIVATE_KEY=”$PRIVATE_KEY” \

· e PARTICIPANT_STORAGE=0x162A433068F51e18b7d13932F27E66a3f99E6890 \

· e ACCESS_MANAGER=0x0165878A594ca255338adfa4d48449f69242Eb8F \

· e REGISTRY=0x4A679253410272dd5232B3Ff7cF5dbB88f295319 \

· v “$PWD”:/workspace -w /workspace \

public.ecr.aws/v7j2z7m9/rayls-axyl-foundry:latest \

sh -lc ‘node — input-type=module <<’”’”’NODE’”’”’

import { createPublicClient, http } from “viem”;

import { privateKeyToAccount } from “viem/accounts”;

const rpc = process.env.RPC_URL;

const key = process.env.PRIVATE_KEY;

const participantStorage = process.env.PARTICIPANT_STORAGE;

const accessManager = process.env.ACCESS_MANAGER;

const registry = process.env.REGISTRY;

if (!rpc || !key || !participantStorage || !accessManager || !registry) { throw new Error(“Missing required environment variable”); }

const account = privateKeyToAccount(key);

const publicClient = createPublicClient({ transport: http(rpc) });

const roles = [

[“ADMIN_ROLE”, 0], [“PRIVATE_NETWORK_OPERATOR”, 15], [“NETWORK_AUDITOR”, 16], [“COMPLIANCE_OFFICER”, 17], [“TOKEN_MANAGER”, 18], ];

const abi = [

{ type: “function”, name: “getRoleAdmin”, stateMutability: “view”, inputs: [{ name: “roleId”, type: “uint8” }], outputs: [{ name: “”, type: “uint8” }] }, { type: “function”, name: “getRole”, stateMutability: “view”, inputs: [{ name: “roleId”, type: “uint8” }], outputs: [{ name: “name”, type: “string” }, { name: “adminRoleId”, type: “uint8” }] }, { type: “function”, name: “hasRole”, stateMutability: “view”, inputs: [{ name: “roleId”, type: “uint8” }, { name: “user”, type: “address” }], outputs: [{ name: “”, type: “bool” }] }, { type: “function”, name: “getAllParticipants”, stateMutability: “view”, inputs: [], outputs: [{ name: “”, type: “tuple[]”, components: [ { name: “participantId”, type: “uint256” }, { name: “status”, type: “uint8” }, { name: “role”, type: “uint8” }, { name: “name”, type: “string” }, { name: “endpoint”, type: “string” } ] }] }, ];

const address = account.address;

console.log(JSON.stringify({ account: address, chainId: await publicClient.getChainId(), roles: await Promise.all(roles.map(async ([label, roleId]) => ({ label, roleId, role: await publicClient.readContract({ address: accessManager, abi, functionName: “getRole”, args: [roleId] }), adminRole: await publicClient.readContract({ address: accessManager, abi, functionName: “getRoleAdmin”, args: [roleId] }), hasRole: await publicClient.readContract({ address: accessManager, abi, functionName: “hasRole”, args: [roleId, address] }) }))), participants: await publicClient.readContract({ address: participantStorage, abi, functionName: “getAllParticipants” }) }, null, 2));

NODE’

# CMD-123 : Grant PRIVATE_NETWORK_OPERATOR and verify the role

docker run — rm — network rayls-axyl_default \

· e RPC_URL=http://private-hub:3445 \

· e PRIVATE_KEY=”$PRIVATE_KEY” \

· e ACCESS_MANAGER=0x0165878A594ca255338adfa4d48449f69242Eb8F \

· e ROLE_ID=15 \

· e TARGET=0x70997970c51812dc3a010c7d01b50e0d17dc79c8 \

· v “$PWD”:/workspace -w /workspace \

public.ecr.aws/v7j2z7m9/rayls-axyl-foundry:latest \

sh -lc ‘node — input-type=module <<’”’”’NODE’”’”’

import { createWalletClient, createPublicClient, http } from “viem”;

import { privateKeyToAccount } from “viem/accounts”;

const rpc = process.env.RPC_URL;

const key = process.env.PRIVATE_KEY;

const accessManager = process.env.ACCESS_MANAGER;

const roleId = Number(process.env.ROLE_ID);

const target = process.env.TARGET;

if (!rpc || !key || !accessManager || !target || !Number.isInteger(roleId)) { throw new Error(“Missing or invalid environment variable”); }

const account = privateKeyToAccount(key);

const transport = http(rpc);

const publicClient = createPublicClient({ transport });

const walletClient = createWalletClient({ account, transport });

const abi = [{

type: “function”, name: “grantRole”, stateMutability: “nonpayable”, inputs: [ { name: “roleId”, type: “uint8” }, { name: “user”, type: “address” } ], outputs: [] }];

const hash = await walletClient.writeContract({

address: accessManager, abi, functionName: “grantRole”, args: [roleId, target] });

const receipt = await publicClient.waitForTransactionReceipt({ hash });

const hasRole = await publicClient.readContract({

address: accessManager, abi: [{ type: “function”, name: “hasRole”, stateMutability: “view”, inputs: [ { name: “roleId”, type: “uint8” }, { name: “user”, type: “address” } ], outputs: [{ name: “”, type: “bool” }] }], functionName: “hasRole”, args: [roleId, target] });

console.log(JSON.stringify({ sender: account.address, target, roleId, transactionHash: hash, blockNumber: receipt.blockNumber.toString(), receiptStatus: receipt.status, gasUsed: receipt.gasUsed.toString(), hasRole }, null, 2));

NODE’

# CMD-124 : Execute and verify participant-status transitions

docker run — rm — network rayls-axyl_default \

· e RPC_URL=http://private-hub:3445 \

· e PRIVATE_KEY=”$PRIVATE_KEY” \

· e PARTICIPANT_STORAGE=0x162A433068F51e18b7d13932F27E66a3f99E6890 \

· e PARTICIPANT_ID=12346 \

· v “$PWD”:/workspace -w /workspace \

public.ecr.aws/v7j2z7m9/rayls-axyl-foundry:latest \

sh -lc ‘node — input-type=module <<’”’”’NODE’”’”’

import { createWalletClient, createPublicClient, http } from “viem”;

import { privateKeyToAccount } from “viem/accounts”;

const rpc = process.env.RPC_URL;

const key = process.env.PRIVATE_KEY;

const storage = process.env.PARTICIPANT_STORAGE;

const participantId = BigInt(process.env.PARTICIPANT_ID);

if (!rpc || !key || !storage || !participantId) { throw new Error(“Missing required environment variable”); }

const account = privateKeyToAccount(key);

const transport = http(rpc);

const publicClient = createPublicClient({ transport });

const walletClient = createWalletClient({ account, transport });

const abi = [

{ type: “function”, name: “updateStatus”, stateMutability: “nonpayable”, inputs: [ { name: “participantId”, type: “uint256” }, { name: “newStatus”, type: “uint8” } ], outputs: [] }, { type: “function”, name: “getParticipant”, stateMutability: “view”, inputs: [{ name: “participantId”, type: “uint256” }], outputs: [ { name: “participantId”, type: “uint256” }, { name: “status”, type: “uint8” }, { name: “role”, type: “uint8” }, { name: “name”, type: “string” }, { name: “endpoint”, type: “string” } ] } ];

async function updateAndVerify(label, newStatus) {

const hash = await walletClient.writeContract({

address: storage, abi, functionName: “updateStatus”, args: [participantId, newStatus] });

const receipt = await publicClient.waitForTransactionReceipt({ hash });

const participant = await publicClient.readContract({

address: storage, abi, functionName: “getParticipant”, args: [participantId] }); console.log(JSON.stringify({ step: label, transactionHash: hash, blockNumber: receipt.blockNumber.toString(),

receiptStatus: receipt.status, gasUsed: receipt.gasUsed.toString(), participant }, null, 2)); }

await updateAndVerify(“ACTIVE_TO_INACTIVE”, 2);

await updateAndVerify(“INACTIVE_TO_ACTIVE”, 1);

NODE’

# CMD-125 : Inspect transaction receipts and raw logs

docker run — rm — network rayls-axyl_default \

· e RPC_URL=http://private-hub:3445 \

· e PARTICIPANT_STORAGE=0x162A433068F51e18b7d13932F27E66a3f99E6890 \

· e TX_INACTIVE=0xdbd838db3bbfdb97659b3d62633d5b47df2608d15c5d25aa47f2791a10254bd2 \

· e TX_ACTIVE=0xcb894dc83d06e0023f49e271fa456704cf7748fdc3521ed33a713679e93e527d \

· v “$PWD”:/workspace -w /workspace \

public.ecr.aws/v7j2z7m9/rayls-axyl-foundry:latest \

sh -lc ‘node — input-type=module <<’”’”’NODE’”’”’

import { createPublicClient, http } from “viem”;

const rpc = process.env.RPC_URL;

const storage = process.env.PARTICIPANT_STORAGE;

const hashes = [process.env.TX_INACTIVE, process.env.TX_ACTIVE];

if (!rpc || !storage || hashes.some((hash) => !hash)) { throw new Error(“Missing required environment variable”); }

const client = createPublicClient({ transport: http(rpc) });

for (const hash of hashes) {

const receipt = await client.getTransactionReceipt({ hash });

const block = await client.getBlock({ blockHash: receipt.blockHash });

console.log(JSON.stringify({ transactionHash: hash, blockNumber: receipt.blockNumber.toString(), blockHash: receipt.blockHash, receiptStatus: receipt.status, gasUsed: receipt.gasUsed.toString(), logs: receipt.logs.map((log) => ({ address: log.address, topics: log.topics, data: log.data })), blockTimestamp: block.timestamp.toString() }, null, 2)); }NODE’

The scripts above are the recorded extracts. The complete command archive and observation report are in the repository. No private-key values are included in the published command records.

## What Do the Three Experiments Establish Collectively?

The three experiments establish a limited set of local observations: a native-value transaction was executed on a local EVM development chain; one participant RPC returned a transaction that another RPC did not return at the observation time; and role-gated participant administration and status changes succeeded in a local PNH environment.

Taken together, these results provide evidence of specific execution and administrative behaviours in the tested environments. They do not independently verify the complete Rayls Sovereign and Private Network architecture, production readiness, institutional suitability, network-wide permission enforcement, or end-to-end transaction confidentiality.

The experiments also illustrate why the evidence must be interpreted according to its scope. The E1 transaction demonstrates the tested native-value transfer, not full EVM equivalence. The E2 RPC difference is an observation affected by unresolved topology and synchronisation conditions, not a privacy proof. The E3 results show selected PNH role and participant-management operations, not enforcement across both private nodes or across separate institutions.

## What Are the Limitations of This Investigation?

The investigation was limited to local development environments and three specific experiments. Its findings should not be extended beyond the behaviours directly tested.

· Local environment: the experiments were conducted in local development infrastructure, not a production banking deployment.

· Limited EVM execution scope: Experiment 01 tested a one-wei native-value transfer only. Solidity contract deployment and contract interaction were not tested.

· Unresolved participant topology: Experiment 02 did not establish participant chain-ID equivalence, genesis equivalence, or a fully operational participant/relayer topology. The RPC visibility difference cannot be attributed to privacy.

· Local PNH scope: Experiment 03 tested selected permissioning and participant-management functions in a local Private Network Hub environment. It did not establish permission enforcement across both private nodes or cross-institution operations.

· Unverified messaging and privacy: end-to-end cross-institution messaging, Enygma delivery-versus-payment, and broader confidentiality behaviour were not tested.

· Evidence gaps: some original static-call invocations were not retained, and the supplied ABI did not decode the ParticipantStorageV1 proxy event from the inspected receipts. Missing or undecoded evidence is not proof that the underlying behaviour is absent.

· No production assurance: the investigation did not assess production security, operational resilience, regulatory compliance, institutional suitability, or the security of a live financial deployment.

These limitations define the boundary of the findings. They do not establish that untested features fail; they mean those features were not verified by this investigation.

## What Can Financial Institutions Learn From These Findings?

Financial institutions should treat architecture documentation, local technical observations, and production assurance as different categories of evidence.

First, EVM compatibility should be tested at the operation level. A successful native-value transfer is useful evidence, but it does not establish that all contract features, precompiles, JSON-RPC methods, or development workflows behave as expected.

Second, transaction visibility should be evaluated with a healthy and demonstrably connected participant topology. A missing transaction response is meaningful only when synchronisation, peer connectivity, node health, and the intended privacy controls have been established.

Third, permissioning should be tested by role and by action. Institutions should verify who can add participants, change participant status, grant roles, deploy contracts, call restricted functions, and administer the network. They should also distinguish a successful administrative operation from proof that every participant and network boundary enforces the same policy.

Finally, a bank should examine who has privileged access to cross-network data and how auditor or regulator access is granted. Encryption, permissioned membership, and auditability solve different problems. Each needs its own technical and governance evidence.

## Conclusion

Taken together, the three experiments establish a limited but useful evidence base: Experiment 01 verified a native-value EVM transaction, Experiment 02 showed that RPC visibility differences cannot be interpreted as privacy without a healthy and synchronised participant topology, and Experiment 03 verified selected role and participant-status operations in a local Private Network Hub. For financial institutions, the central lesson is that EVM execution, participant permissioning, transaction confidentiality, and audit access must each be evaluated through separate operational evidence. Architecture documentation explains the intended design; controlled testing establishes what has actually been demonstrated.

## Frequently Asked Questions?

What is a permissioned EVM network?

It is an Ethereum-compatible execution environment in which network membership or specific actions are restricted to approved institutions, accounts, or roles.

Why might a bank choose a permissioned EVM network?

It may provide smart-contract compatibility while allowing institutions to control membership, governance, infrastructure, and access to transaction information. Whether it meets a bank’s requirements depends on the actual deployment and controls.

Is every enterprise blockchain an EVM network?

No. Enterprise blockchain systems use different execution environments and architectures. EVM compatibility is a specific technical property, not a general feature of every enterprise ledger.

What is the difference between a permissioned network and a private transaction?

Permissioning controls who may participate or perform actions. Transaction privacy controls who can see transaction details. A permissioned network can still expose some transaction data to multiple participants or privileged operators.

How does Rayls structure its institutional network?

Its documented architecture separates individual Rayls Sovereign ledgers from the shared Rayls Private Network Hub used to coordinate approved cross-institution activity. Rayls Public Chain is a separate permissionless environment.

What did the three independent experiments establish?

They established a successful native-value transfer on a local EVM development chain, an RPC visibility difference that could not be attributed to privacy, and selected role and participant-status operations in a local PNH environment.

Does Experiment 02 prove that Rayls provides transaction privacy?

No. Participant B did not return the transaction at the time of observation, but the participant topology and synchronisation state were not sufficiently established to attribute that result to a privacy mechanism.

What is the difference between permissioning and confidentiality?

Permissioning determines who can join or perform restricted actions. Confidentiality determines which parties can read transaction payloads, balances, metadata, or contract state. They require separate controls and separate testing.

What is Enygma?

Enygma is part of the Rayls privacy-related technology context described in Rayls materials. Enygma functionality was outside the scope of these three experiments and was not independently tested in this investigation.

Why test a local environment instead of a production network?

A local environment allows specific operations to be examined under controlled conditions without implying access to or making changes on a production financial network. However, local results do not establish production readiness or behaviour.

## References and Technical Documentation

The following primary sources support the platform descriptions and technical architecture discussed in this article.

Permissioned EVM infrastructure

Hyperledger Besu — Private Networks

https://docs.besu-eth.org/private-networks

ZKsync — Prividium Overview

https://docs.zksync.io/zk-stack/prividium/overview

Polygon — Build a Private Blockchain for Your Institution with Privacy Upgrade to Polygon CDK

https://polygon.technology/blog/build-a-private-blockchain-for-your-institution-with-privacy-upgrade-to-polygon-cdk

Rayls architecture and technical documentation

Rayls — Sovereign Architecture and Components

https://docs.rayls.com/docs/rayls-sovereign-architecture

Rayls — Private Network Technical Architecture

https://docs.rayls.com/docs/private-network-architecture

Rayls — Rayls Private Networks

https://docs.rayls.com/docs/rayls-private-networks

Rayls — Private Network Auditor Explorer

https://docs.rayls.com/docs/private-network-auditor-explorer

Independent technical investigation

Independent Verification of Rayls Sovereign and Private Network ,Public GitHub Evidence Archive

https://github.com/PeterHelmes/Independent-Verification-of-Rayls-Sovereign-and-Private-Network

The GitHub repository contains the experiment reports, methodology, recorded command outputs, JSON-RPC evidence, and final findings used in the independent investigation.


