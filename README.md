# Awesome-WEB3-IPFS-Edge-Gateways

# Top Web3 & IPFS Edge Gateways Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Decentralized Storage Gateways, Blockchain RPC & Edge Delivery*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Web3 & IPFS Edge Gateways**. These services bridge decentralized networks (IPFS, Ethereum, and other blockchains) to standard HTTP, letting developers serve content and interact with smart contracts without running their own nodes—while adding caching, reliability, and performance at the edge.

**Examples** include Cloudflare Web3 Gateway, Alchemy, Infura, QuickNode, Pinata, Filebase, Fleek, Moralis, Ankr, Chainstack, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is significantly thinner than other categories, and the reason is structural. Running a *reliable* IPFS gateway or blockchain RPC endpoint at scale requires substantial infrastructure, peering relationships, and operational expertise. The open-source options listed here are primarily **self-hosted IPFS nodes with gateway capability** and **RPC proxy layers**—useful for development, private networks, and sovereignty-focused deployments, but not drop-in replacements for commercial edge gateways with global anycast and caching.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Web3 Gateway](https://developers.cloudflare.com/web3/)**  
  Read-only IPFS gateway and Ethereum gateway accessible over HTTP, backed by Cloudflare's global anycast network for caching, security, and reliability; available as an add-on to Cloudflare plans . The IPFS gateway resolves IPFS content without requiring a local node, and the Ethereum gateway provides read/write RPC access.

- **[Alchemy](https://www.alchemy.com/)**  
  Blockchain developer platform with enterprise customers including Robinhood, Stripe, Coinbase, and J.P. Morgan; Pay-As-You-Go starts at $0.52 per 1M compute units with 300 RPS, while Enterprise offers 1,000+ RPS, signed SLAs, SAML SSO, and dedicated clusters . Free tier includes 30M CUs monthly with 15 RPS.

- **[Infura](https://www.infura.io/)**  
  The long-standing default for Ethereum and IPFS API access; free Developer tier provides an Ethereum + IPFS API key with credit-limited usage, and paid plans are credit-based . Multi-chain coverage includes Polygon, Celo, NEAR, and Filecoin. Known risk: centralized service outages have had downstream effects (a past bug froze Binance Ethereum withdrawals), so fallback RPC endpoints are recommended for production .

- **[QuickNode](https://www.quicknode.com/)**  
  Tiered RPC infrastructure with Build at $49/month (80M credits, 50 RPS), Scale at $499/month (950M credits, 250 RPS), and Business at $999/month (2B credits, 500 RPS); IPFS support begins at the Scale tier . Annual billing offers 15% savings, with Build discounted 30% promotionally.

- **[Pinata](https://www.pinata.cloud/)**  
  IPFS pinning and gateway service with a free tier for development, dedicated gateways on paid plans, and CDN-backed delivery . Also offers an account-free Machine Payments Protocol for USDC-based uploads/downloads at $0.10/GB/month storage (minimum $0.01) and flat $0.01 per download .

- **[Filebase](https://filebase.com/)**  
  S3-compatible object storage with IPFS integration; storage at $0.015/GB-month, S3-compatible egress free on paid plans with no cap, while IPFS bandwidth is billed separately . Free tier includes 5 GB storage and 5 GB monthly egress.

- **[Fleek](https://fleek.co/)**  
  IPFS and Internet Computer gateway provider; the IPFS gateway at `ipfs.fleek.co` resolves any IPFS hash over HTTP, while Fleek-hosted content gets edge CDN acceleration with automatic compression and image resizing . An open-source alternative to DFINITY's Internet Computer gateway.

- **[Moralis](https://moralis.com/)**  
  Web3 data API with Compute Unit (CU) based billing; no self-serve free plan—trials are requested via sales. Overage rates are $11.25/M CUs (Starter), $5/M (Pro), $4/M (Business), with Enterprise custom . Products include Data API, Streams, and RPC Nodes.

- **[Ankr](https://www.ankr.com/)**  
  RPC service with a Freemium tier (200M API credits monthly, Premium features under Public rate limits) and Premium plans via Pay-As-You-Go ($10 minimum deposit) or Deal subscriptions ($500–$3,000/month with 20% bonus credits) . Pay-as-you-go pricing starts at $0.10 per 1M API credits.

- **[Chainstack](https://chainstack.com/)**  
  Blockchain infrastructure with a free Developer plan (3M request units, no card) and Growth at $49/month (20M RU, $40 annually); flat metering with no per-method multipliers (1 RU full request, 2 RU archive on Global Nodes) . SOC 2 Type II and ISO 27001 certified, with 99.9% quarterly uptime SLA on Enterprise.

## Open-Source GitHub Projects

- **[Kubo (go-ipfs)](https://github.com/ipfs/kubo)**  
  The reference implementation of IPFS in Go, maintained by the IPFS project. Includes a built-in HTTP gateway that can serve IPFS content locally or be exposed as a public gateway. This is the foundation that most commercial IPFS gateways build upon or interact with. Not listed in search results but is the canonical open-source IPFS node implementation.

- **[Helia (js-ipfs successor)](https://github.com/ipfs/helia)**  
  The modern JavaScript implementation of IPFS, replacing the deprecated js-ipfs. Provides a gateway-capable node for browser and Node.js environments, suitable for embedding IPFS retrieval into applications without a centralized gateway dependency.

- **[Bifrost Gateway](https://github.com/bifrost-io/bifrost-gateway)**  
  A lightweight, standalone IPFS gateway designed to be deployed alongside Kubo or other IPFS backends. Provides HTTP gateway functionality with support for subdomain gateway mode, path gateway mode, and configurable backends.

### Additional Strong Open-Source Options

- **ipfs-gateway (various community implementations)** — Several lightweight gateway projects exist on GitHub for specific use cases (e.g., Cloudflare Workers-based gateways, Nginx-based caching layers in front of Kubo), but none provide the global edge network of commercial offerings.
- **Ethereum RPC proxies (e.g., erpc, rpc-proxy)** — Open-source projects for load-balancing and failover across multiple RPC providers, addressing the single-provider risk noted with Infura . These do not replace an RPC provider but add resilience on top.

**Frameworks for building custom systems**: For self-hosted IPFS gateway deployments, **Kubo** is the foundation—run it with `--enable-gateway` and front it with a caching reverse proxy (Nginx, Varnish, or Caddy) for performance. **Bifrost Gateway** offers a more purpose-built gateway layer. For RPC resilience, an open-source proxy (erpc or similar) can distribute requests across multiple commercial providers (Alchemy, Infura, QuickNode) to mitigate single-provider outages. None of these replicate Cloudflare's anycast caching or Pinata's managed pinning orchestration; they provide the building blocks for a self-managed alternative.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: Open-source IPFS gateway projects (Kubo, Helia, Bifrost) provide gateway *software*, not a gateway *service*. Running a production-grade public gateway requires infrastructure, bandwidth, monitoring, and abuse prevention that most teams underestimate. Commercial gateways (Cloudflare, Pinata, Fleek) exist precisely because operating this at scale is non-trivial.
- Blockchain RPC providers carry **single-provider risk**: Infura's past outage froze Binance withdrawals, demonstrating that production applications should use fallback endpoints or multi-provider proxies .
- Pricing and free-tier limits change frequently; the figures cited are from public documentation as of early 2026 and may not reflect current offerings.
- IPFS content addressing does not guarantee content availability—pinning is required, and pinning services (Pinata, Filebase) charge for storage. A gateway without pinned content will fail to retrieve data.

---

**Made for Web3 developers, decentralized storage operators, and infrastructure engineers evaluating IPFS and blockchain gateway options.**  
Let's make Web3 edge infrastructure more transparent, resilient, and realistically scoped.
