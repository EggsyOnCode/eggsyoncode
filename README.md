# Farzan Saqib

I work on infrastructure for institutional finance and tokenized assets: the systems that originate a trade, secure the collateral behind it, and look after it until it closes.

I'm a founding engineer at [Lombard Systems](https://lombardsystems.com), which builds financing infrastructure for tokenized securities. The platform covers borrowing against tokenized equities, funds and Treasuries, with repo and futures in build.

## What I work on

- **Custody and collateral:** integrations with custodians and wallet providers such as Fireblocks and Dfns, so assets can be pledged without leaving the owner's account.
- **Pricing:** market data and price feed integrations, and real-time mark-to-market valuation.
- **Loan servicing:** monitoring, margin calls, repayments, defaults and liquidations. The back-office work that keeps a loan healthy after it is funded.
- **Trading and settlement:** FIX connectivity to trading desks, event-driven services, and ledgers including Canton, Ethereum and Solana.

## What I'm exploring

- **Private credit:** how loans and receivables can be verified, monitored and serviced with less manual work.
- **Agentic AI in these markets:** agents that take on real operational work, with every step checked.

## Selected work

| Project | What it does | Built with |
|---|---|---|
| [**factorcheck**](https://github.com/EggsyOnCode/factorcheck) | Lets competing financiers catch fake or double-sold invoices without showing each other their books. Uses zkTLS evidence, a threshold VOPRF and a public Merkle log. Working prototype. | Rust, Solidity |
| [**liqfacility**](https://github.com/EggsyOnCode/liqfacility) | Lines up committed buyers for tokenized-stock loans while the stock market is closed. Cut borrowers' liquidation costs by about 60% in a backtest. | Go, Solidity |
| [**velho-exchange**](https://github.com/EggsyOnCode/velho-exchange) | Exchange prototype with order books, a matching engine, an HTTP API and a market maker. | Go |
| [**xenolith**](https://github.com/EggsyOnCode/xenolith) | Modular blockchain built around adapters and plugins. | Go |
| [**eavesdrop**](https://github.com/EggsyOnCode/eavesdrop) | Experimental cross-chain messaging, inspired by Chainlink CCIP and Off-Chain Reporting. | Go |

I was also a core contributor to the first version of [MetaOrcha](https://github.com/solvent-labs-org/metaorcha-archive-2026h1), an open-source runtime that runs AI agents built on different protocols as one verified workflow. Before Lombard I led development of [ArmChain](https://armchain.org), an EVM-compatible blockchain with post-quantum signatures.

## Tools

Go, Rust, TypeScript, Solidity, Daml and Python. Kubernetes, Kafka, PostgreSQL, gRPC, Terraform and AWS.

## Find me

[Website and writing](https://eggsyoncode.dev) · [LinkedIn](https://linkedin.com/in/farzansaqib) · [Email](mailto:farzansaqib.work@gmail.com)
