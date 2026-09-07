### Gabriel Rondon

I bring frontier technology into institutions that can't afford to break: banks, insurers, retailers, crypto exchanges, and now the beef supply chain. Founder of [DeFarm](https://defarm.net), agricultural traceability on Stellar, and of [Tuturama](https://tuturama.com), an AI-native software factory in Estonia (open repos at [github.com/tuturama](https://github.com/tuturama)). Linux kernel and open source contributor.

#### Recognition

<p>
  <a href="https://gabrielrondon.github.io/gabrielrondon/ftt17/"><img src="assets/french-tech.svg" height="90" alt="La French Tech" title="French Tech Ticket, Season 2 laureate (2017): the story"></a>
  <a href="https://gabrielrondon.github.io/gabrielrondon/bpifrance/"><img src="assets/bpifrance.svg" height="90" alt="Bpifrance" title="French Tech Ticket grant, contracted and paid via Bpifrance: the story"></a>
  <a href="https://gabrielrondon.github.io/gabrielrondon/stellar/"><img src="assets/stellar.svg" height="90" alt="Stellar" title="Stellar Community Fund Build Award (DeFarm): the story"></a>
  <a href="https://gabrielrondon.github.io/gabrielrondon/sorbonne/"><img src="assets/paris1.svg" height="90" alt="Université Paris 1 Panthéon-Sorbonne" title="M.Sc. Innovation &amp; Technology Management (2016): the story"></a>
</p>

- **French Tech Ticket**, Season 2 laureate (2017): WiseReader, one of 70 startups selected from 2,700 applications to the French government program, run in partnership with Bpifrance and Business France; incubated at Paris&amp;Co Le Cargo. [Official press kit, economie.gouv.fr](https://presse.economie.gouv.fr/wp-content/uploads/2020/12/f1b3192eb719b96fd0f4ae89e0c97476.pdf) ([archived](https://web.archive.org/web/20260821152842/https://presse.economie.gouv.fr/wp-content/uploads/2020/12/f1b3192eb719b96fd0f4ae89e0c97476.pdf))
- **Stellar Community Fund**, Build Award: DeFarm. [Project page](https://communityfund.stellar.org/project/defarm-tuy)
- **Université Paris 1 Panthéon-Sorbonne**: M.Sc. Innovation & Technology Management (2016)

#### Linux kernel: 12 commits in mainline

Full list: [torvalds/linux author view](https://github.com/torvalds/linux/commits/master/?author=gabrielrondon&since=2026-03-01&until=2026-09-01) · [git.kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Gabriel+Rondon)

Highlights:

- [`467716c1cc19`](https://github.com/torvalds/linux/commit/467716c1cc19bc7172b7ac23a1d8bf791f5c0c6b) staging: most: video: remove redundant cleanup in comp_exit()
- [`7328d444c19e`](https://github.com/torvalds/linux/commit/7328d444c19eb31a2b6033969ff4fd170309326c) iio: adc: ti-ads8688: use read_avail for available attributes
- [`7198b881fb00`](https://github.com/torvalds/linux/commit/7198b881fb00526f6e1125bba0a24e7dc8d95a90) iio: accel: bmc150: use sysfs_emit() in show functions

plus 9 more cleanups across staging/most and staging/iio, accepted by Greg Kroah-Hartman and Jonathan Cameron.

#### Stellar

Stellar Community Fund Build Award grantee: [DeFarm](https://defarm.net/stellar) runs agricultural traceability on Stellar mainnet, anchoring livestock records with Soroban.

- [stellar-cli #2461](https://github.com/stellar/stellar-cli/pull/2461): JSON parser EOF fix, merged upstream

#### Security for AI agents

- [tuturama/agent-security](https://github.com/tuturama/agent-security): skills that audit and harden agents. SSRF gate audit with 40 test vectors, threat model for agentic spend, MCP visibility audit, signed audit log with a runnable verifier. MIT.
- [gstack #2811](https://github.com/garrytan/gstack/pull/2811): block the whole IPv4 link-local range in the browse daemon's navigation gate (open)
- [x402-mcp-stellar #3](https://github.com/jamesbachini/x402-mcp-stellar/issues/3): threat model for agentic spend and a phased hardening proposal

#### Merged elsewhere

- [Foundry #15665](https://github.com/foundry-rs/foundry/pull/15665): compact trace labels, folded into the trace options consolidation
- [FediMint](https://github.com/fedimint/fedimint): 3 PRs merged ([#8409](https://github.com/fedimint/fedimint/pull/8409), [#8416](https://github.com/fedimint/fedimint/pull/8416), [#8420](https://github.com/fedimint/fedimint/pull/8420))
- [Rig #1582](https://github.com/0xPlaygrounds/rig/pull/1582): OpenAI stream failure capture, released in rig-core 0.34.1
