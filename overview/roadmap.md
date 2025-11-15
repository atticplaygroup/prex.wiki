# Roadmap

## Complete documentation

- [x] Implement functions
    - [x] Get Sui public key
    - [x] List services and accounts
    - [x] Option to disable quota control
    - [ ] API tests for withdraw and related cron jobs
- [x] Guides
    - [x] An storage server
    - [x] Move registration to a separate guide
    - [x] CLI tool for transferring money
- [ ] How-Tos
    - [ ] Build a chatbot
    - [x] Build an email server
- [ ] Demo application
- [ ] Configuration
- [ ] Contribution guidelines
- [ ] Reference

## PAID Services

### General Purpose

- [ ] Prex
    - [x] Allow unauthenticated GET methods for resources
    - [ ] Sponsoring other accounts to pay
    - [ ] Clean withdrawals too stale with low priority fees
    - [ ] Unify payments like blockchains, traditional payments like Stripe, and from other Prex instances
    - [ ] Replay withdrawals with the same transaction digest
- [ ] User agent
    - [x] Basic functionality
        - [x] Automate quota fetching for Prex itself
    - [ ] ~~Budget Pacing algorithm~~
    - [ ] Aggregate reputation, quality, and price information from indices
        - [ ] Dynamically adjust trust among indexes
    - [ ] Decouple Pkv block broker and wallet (exchanger) logic. Make them reuseable in general.
- [ ] External PAID Services
    - [ ] Add or remove trusted exchanges
    - [ ] Resale of remaining balances and storage in pkv
    - [ ] Library for token auth
    - [ ] Dynamic pricing algorithm for token issue based on service load
    - [x] Protocol to resolve global service ID conflicts
    - [ ] Refactor session management of Pkv into a reuseable library

### Special Purpose

- [ ] PAID Index service
    - [ ] Basic functionality
        - [ ] Content sponsoring like ads
        - [ ] Automate index sinker from model inference signed contents
    - [ ] Service quality monitor
    - [ ] Service provider reputation, possibly with adversarial bandits
- [ ] PAID Model inference
    - [ ] Basic functionality
        - [ ] Model training
            - [ ] Spam classifier
        - [ ] Model inference
- [x] PAID Storage
    - [x] Cache
    - [x] NoSQL DB
    - [x] Object storage

## Non-PAID Services

- [ ] A Separate Authentication Server
    - [ ] OAuth registration and authentication for email demo application
- [ ] User tracking
    - [ ] Fraud detection
- [ ] Model training
