# Contractualization Module

## Project Description

The Contractualization Module aims to manage the generation and administration of bilateral and ecosystem contracts within the Prometheus X (PTX) dataspace.

## Technical Prerequisites

The module is implemented using a Node.js and MongoDB stack, written in TypeScript, and utilizes Mongoose and Express.

## Installation and Configuration Instructions

See README file.

## Bilateral Contract

A bilateral contract is useful when exchanging data between two B2B participants. This contract is offered by the resource provider.

### Managing Bilateral Contracts

#### CRUD Routes

- [Create a contract](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-GET-all): `POST /bilaterals/`
- Get all contracts: `GET /bilaterals/all/`
- Get contracts for a given DID: `GET /bilaterals/for/:did`
- Get a contract: `GET /bilaterals/:id`
- Update a contract: `PUT /bilaterals/:id`

#### Adding Negotiators

- Add a contract negotiator: `PUT /bilaterals/negotiator/:id`

#### Signing

- Sign a contract: `PUT /bilaterals/sign/:id`
- Revoke a contract signature: `DELETE /bilaterals/sign/revoke/:id/:did`

#### Injecting ODRL Contractual Policy

- Inject a policy: `PUT /bilaterals/policy/:id`
- Inject policies: `PUT /bilaterals/policies/:id`

#### Resource Access Management

- Check data exploitability: `POST /bilaterals/check-exploitability/:id`

## Ecosystem Contract (Data Space Use Case)

An ecosystem contract or "Data Space Use Case" is a contract established between several participants wishing to share resources. This contract is administered by an orchestrator who will be responsible for its creation.

### Managing Ecosystem Contracts

#### CRUD

- Create a contract: `POST /contracts/`
- Get all contracts: `GET /contracts/all/`
- Get contracts for a given DID: `GET /contracts/for/:did`
- Get a contract: `GET /contracts/:id`
- Update a contract: `PUT /contracts/:id`

#### Signing

- Sign a contract: `PUT /contracts/sign/:id`
- Revoke a contract signature: `DELETE /contracts/sign/revoke/:id/:did`

#### Access Control

- Check exploitability by role: `POST /contracts/role/exploitability/:id/:role`

#### Digital Policy Management

##### Role and Obligation

- Inject a policy: `PUT /contracts/policy/:id`
- Inject policies: `PUT /contracts/policies/:id`
- Inject policies for a role: `PUT /contracts/policies/role/:id`
- Inject policies for roles: `PUT /contracts/policies/roles/:id`

##### Service Offerings

- Get policy for a service offering: `GET /contracts/serviceoffering/:id`
- Inject offering policies: `PUT /contracts/policies/offering/:id`
- Delete offering policies: `DELETE /contracts/policies/offering/:contractId/:offeringId/:participantId`

#### Data Processing Chain

- List available data processings in the contract chain: `GET /contracts/processings/:id`
- Add data processing chain to the contract: `POST /contracts/processings/:id`
- Insert a new data processing into the chain at a specific index: `PUT /contracts/processings/insert/:id/:index`
- Update a specific data processing in the chain: `PUT /contracts/processings/update/:id`
- Delete a specific data processing in the chain: `DELETE /contracts/processings/:id`
- Delete a specific data processing in the chain by index: `DELETE /contracts/processings/:id/:index`