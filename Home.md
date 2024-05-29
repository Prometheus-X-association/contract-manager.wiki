# Contractualization Module

This project is using [the PTX ODRL Manager](https://github.com/Prometheus-X-association/odrl-manager/wiki)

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

- [Create a contract](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-POST-‐-Create): `POST /bilaterals/`
- [Get all contracts](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-GET-‐-All): `GET /bilaterals/all/`
- [Get contracts for a given DID](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-GET-‐-For): `GET /bilaterals/for/:did`
- [Get a contract](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-GET-‐-One): `GET /bilaterals/:id`
- [Update a contract](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-PUT-‐-Update): `PUT /bilaterals/:id`

#### Adding Negotiators

- [Add a contract negotiator](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-PUT-‐-Negociator): `PUT /bilaterals/negotiator/:id`

#### Signing

- [Sign a contract](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-PUT-‐-Sign): `PUT /bilaterals/sign/:id`
- [Revoke a contract signature](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-DELETE-‐-Revoke-Signature): `DELETE /bilaterals/sign/revoke/:id/:did`

#### Injecting ODRL Contractual Policy

- [Inject a policy](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-PUT-‐-Policy): `PUT /bilaterals/policy/:id`
- [Inject policies](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-PUT-‐-Policies): `PUT /bilaterals/policies/:id`

#### Resource Access Management

- [Check data exploitability](/Prometheus-X-association/contract-manager/wiki/Bilateral-Contract-POST-‐-Policy-Exploitability): `POST /bilaterals/check-exploitability/:id`

## Ecosystem Contract (Data Space Use Case)

An ecosystem contract or "Data Space Use Case" is a contract established between several participants wishing to share resources. This contract is administered by an orchestrator who will be responsible for its creation.

### Managing Ecosystem Contracts

#### CRUD

- [Create a contract](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-POST-‐-Create): `POST /contracts/`
- [Get all contracts](/Prometheus-X-association/contract-manager/wiki/Ecoystem-Contract-GET-‐-All): `GET /contracts/all/`
- [Get contracts for a given DID](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-GET-‐-For): `GET /contracts/for/:did`
- [Get a contract](/Prometheus-X-association/contract-manager/wiki/Ecoystem-Contract-GET-‐-One): `GET /contracts/:id`
- [Update a contract](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-PUT-‐-Update): `PUT /contracts/:id`

#### Signing

- [Sign a contract](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-PUT-‐-Sign): `PUT /contracts/sign/:id`
- [Revoke a contract signature](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-DELETE-‐-Revoke-Signature): `DELETE /contracts/sign/revoke/:id/:did`

#### Access Control

- [Check exploitability by role](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-POST-‐-Policy-Exploitability): `POST /contracts/role/exploitability/:id/:role`

#### Digital Policy Management

##### Role and Obligation

- [Inject a policy](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-PUT-‐-Policy): `PUT /contracts/policy/:id`
- [Inject policies](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-PUT-‐-Policies): `PUT /contracts/policies/:id`
- [Inject policies for a role](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-PUT-‐-Policies-For-Role): `PUT /contracts/policies/role/:id`
- [Inject policies for roles](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-PUT-‐-Policies-For-Roles): `PUT /contracts/policies/roles/:id`

##### Service Offerings

- [Get a service offering](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-Get-‐-Service-Offering): `GET /contracts/serviceoffering/:id`
- [Inject offering policies](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-PUT-‐-Policies-for-Offering): `PUT /contracts/policies/offering/:id`
- [Delete offering policies](/Prometheus-X-association/contract-manager/wiki/Ecosystem-Contract-DELETE-‐-Policies-For-Offering): `DELETE /contracts/policies/offering/:contractId/:offeringId/:participantId`

#### Data Processing Chain (WIP)

- [List available data processings in the contract chain](/Prometheus-X-association/contract-manager/wiki/): `GET /contracts/processings/:id`
- [Add data processing chain to the contract](/Prometheus-X-association/contract-manager/wiki/): `POST /contracts/processings/:id`
- [Insert a new data processing into the chain at a specific index](/Prometheus-X-association/contract-manager/wiki/): `PUT /contracts/processings/insert/:id/:index`
- [Update a specific data processing in the chain](/Prometheus-X-association/contract-manager/wiki/): `PUT /contracts/processings/update/:id`
- [Delete a specific data processing in the chain](/Prometheus-X-association/contract-manager/wiki/): `DELETE /contracts/processings/:id`
- [Delete a specific data processing in the chain by index](/Prometheus-X-association/contract-manager/wiki/): `DELETE /contracts/processings/:id/:index`