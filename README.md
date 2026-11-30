# Awesome AI Security Engineers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI agents that do the work of a security engineer: they read your code, find vulnerabilities, prove them exploitable, and ship the fix.

Security reviews used to happen once or twice a year. AI security engineers review every commit, attack staging environments on demand, and keep investigating between releases. This list tracks the products, open-source agents, agent skills, and benchmarks behind that shift.

## Contents

- [AI Security Engineers](#ai-security-engineers)
- [Cryptography and Zero-Knowledge](#cryptography-and-zero-knowledge)
- [Smart Contract Auditors](#smart-contract-auditors)
- [Autonomous Pentesters](#autonomous-pentesters)
- [From the Labs](#from-the-labs)
- [Open Source Agents](#open-source-agents)
- [Agent Skills](#agent-skills)
- [Benchmarks](#benchmarks)
- [Tools Agents Call](#tools-agents-call)
- [Reading](#reading)
- [Related](#related)

## AI Security Engineers

Products that connect to your repositories and audit the code continuously.

- [zkao](https://zkao.io) - AI security engineer for your repository from [zkSecurity](https://www.zksecurity.xyz), the cryptography-focused audit firm. Audits every change in CI via the [zkao GitHub Action](https://github.com/zksecurity/zkao-action), keeps investigating between releases, and builds on zkSecurity's audit practice — the same auditors who review cryptographic and zero-knowledge systems professionally.
- [0.security](https://0.security/) - Pull-request scanning, vulnerability discovery, and pentesting, with findings reproduced in a sandbox and fixes delivered in the PR.
- [Aikido Security](https://www.aikido.dev/) - Developer security platform with AI code audits, PR reviews, autonomous pentesting, and auto-remediation alongside dependency, secrets, and cloud scanning.
- [Almanax](https://www.almanax.ai/) - AI security engineer with codebase scans, PR reviews, threat modeling, and natural-language rules. Joined depthfirst in 2026.
- [Bynario](https://bynar.io/) - Finds, validates, and prioritizes exploitable vulnerabilities, including in software without source access.
- [Cantina Apex](https://www.cantina.security/apex) - Enterprise AI code analyzer from Spearbit and Cantina that traces logic flaws and chained exploits across source, dependencies, and running systems.
- [Corgea](https://corgea.com/) - AI-native SAST aimed at business-logic and authorization flaws, with review-ready fixes.
- [depthfirst](https://depthfirst.com/) - Continuous security platform with agents for code review, supply chain, secrets, and agentic pentesting.
- [Detail](https://detail.dev/) - Runs your repository in a sandbox to confirm bugs by executing code, then delivers fixes as PRs or tickets.
- [Endor Labs](https://www.endorlabs.com/) - Reachability-based dependency security plus AI SAST and security workflows that run inside coding agents.
- [Ghost Security](https://ghostsecurity.ai/) - Enterprise security agents with controlled deployment and auditable actions.
- [Octane](https://www.octane.security/) - Agentic source analysis that traces execution paths to exploitable bugs, with continuous repository checks.
- [Trent AI](https://trent.ai/) - Agentic AppSec platform whose agents scan code, infrastructure, and runtime, judge risk, and remediate.
- [V12](https://v12.sh/) - Autonomous vulnerability discovery and exploit research from the founders of Zellic.
- [Winfunc](https://winfunc.com/) - Source-to-sink analysis with executable proofs of concept, per-PR scans, and patches delivered as pull requests.
- [ZeroPath](https://zeropath.com/) - AI-native AppSec covering code, dependencies, secrets, and infrastructure configuration, with exploitability validation and automatic patches.

## Cryptography and Zero-Knowledge

Circuits, proof systems, and cryptographic libraries fail in ways general-purpose scanners miss: under-constrained signals, broken Fiat-Shamir transcripts, unsound verifiers.

- [zkao](https://zkao.io) - The only entry here built from a professional audit practice, carrying zkSecurity's auditors and methodology into an agent. Finds the bugs ZK circuits, proof systems, and cryptographic code hide — under-constrained signals, broken Fiat-Shamir, unsound verifiers — including in [Aleo and Leo programs](https://blog.zksecurity.xyz/posts/zkao-aleo-integration/).
- [Circomspect](https://github.com/trailofbits/circomspect) - Static analyzer and linter for Circom circuits.
- [Picus](https://github.com/Veridise/Picus) - Proves ZK circuits are not under-constrained using an SMT solver.

## Smart Contract Auditors

Agents specialized in on-chain code.

- [AuditAgent](https://auditagent.nethermind.io/) - Self-serve auditor from Nethermind Security for Solidity, Cairo, and Solana programs.
- [Auron](https://www.auron.xyz/) - Multi-agent auditor that moves from context building to threat modeling to exploit investigation, and backs every finding with a working PoC.
- [CertiK AI Auditor](https://aiauditor.certik.com/) - Parallel scanners and a multi-stage validator, built on a knowledge base of real exploits and audit findings.
- [Olympix](https://olympix.security/) - Pre-deployment security combining static analysis, test generation, mutation testing, and PoC generation.
- [Savant Chat](https://savant.chat/) - AI auditor for smart contracts, ZK circuits, node infrastructure, and off-chain code.
- [SherlockAI](https://sherlock.xyz/solutions/ai) - Scans every commit and PR, trained on audit data and methodology from top contest researchers.
- [SolidityScan](https://solidityscan.com/) - Scanner with 700+ detectors and AI remediation suggestions, from CredShields.

## Autonomous Pentesters

Agents that attack running systems rather than read source.

- [Armadin](https://www.armadin.com/) - Agent swarms that find, validate, and help fix exploitable attack paths across an enterprise.
- [Horizon3.ai NodeZero](https://horizon3.ai/nodezero/) - Attacks networks, cloud, and Active Directory from an assumed-breach position and returns proof of exploit.
- [XBOW](https://xbow.com/) - Autonomous offensive testing of applications and APIs, with exploit evidence and fix retests.
- [Xora](https://getxora.ai/) - Reads your source, attacks a staging environment, and returns working exploit evidence.

## From the Labs

Security agents announced by frontier AI labs.

- [Aardvark](https://openai.com/index/introducing-aardvark/) - OpenAI's agentic security researcher that monitors commits, validates bugs in a sandbox, and proposes patches.
- [Big Sleep](https://projectzero.google/2024/10/from-naptime-to-big-sleep.html) - Google Project Zero and DeepMind's vulnerability-research agent, which found an exploitable bug in SQLite before release.
- [CodeMender](https://deepmind.google/blog/introducing-codemender-an-ai-agent-for-code-security/) - Google DeepMind agent that patches vulnerabilities and rewrites code to remove whole classes of them.

## Open Source Agents

- [Buttercup](https://github.com/trailofbits/buttercup) - Trail of Bits' cyber reasoning system from the DARPA AI Cyber Challenge; finds and patches vulnerabilities.
- [Claude Code Security Review](https://github.com/anthropics/claude-code-security-review) - Anthropic's GitHub Action that reviews pull requests for security issues.
- [Finite Monkey Engine](https://github.com/BradMoonUESTC/finite-monkey-engine) - One of the first LLM-driven smart contract audit engines.
- [GPTScan](https://github.com/GPTScan/GPTScan) - Research tool pairing GPT with static analysis to find logic bugs in smart contracts.
- [Hound](https://github.com/scabench-org/hound) - Language-agnostic auditor that builds and refines knowledge graphs of the system for deep, iterative reasoning.
- [Mantis](https://github.com/google/mantis) - Google's modular toolkit that drives coding agents to find, reproduce, and patch vulnerabilities.
- [open·kritt](https://github.com/Kritt-ai/open-kritt) - Self-hosted platform for chaining security-research prompts into workflows across model providers.

## Agent Skills

Skills and plugins that turn a general coding agent such as Claude Code or Codex into an auditor.

- [Agentic Bug Hunter](https://github.com/awarexone/Agentic-Bug-Hunter) - End-to-end bug bounty automation in the terminal, from recon to report.
- [claudit](https://github.com/marchev/claudit) - Writes up and formats audit findings.
- [contract-auditor](https://github.com/DarkNavySecurity/web3-skills/tree/main/contract-auditor) - Smart contract audit skill from DarkNavy Security.
- [forefy/.context](https://github.com/forefy/.context) - Bundle of security audit skills.
- [grimoire](https://github.com/JoranHonig/grimoire) - Co-auditor skill that works alongside you rather than running unattended.
- [nemesis-auditor](https://github.com/0xiehnnkta/nemesis-auditor) - Adversarial audit skill that attacks the code instead of reviewing it.
- [OpenZeppelin Skills](https://github.com/OpenZeppelin/openzeppelin-skills) - Secure-development guardrails for writing contracts.
- [Pashov Audit Group Skills](https://github.com/pashov/skills) - Multi-pass Solidity audit over Foundry or Hardhat projects.
- [plamen](https://github.com/PlamenTSV/plamen) - Autonomous web3 audit skill.
- [QuillShield Skills](https://github.com/quillai-network/quillshield_skills) - QuillAI's audit methodology packaged as skills.
- [safe-solana-builder](https://github.com/Frankcastleauditor/safe-solana-builder) - Secure Rust and Solana development guardrails.
- [sc-auditor](https://github.com/Archethect/sc-auditor) - Smart contract audit skill.
- [scv-scan](https://github.com/kadenzipfel/scv-scan) - Scans for common smart contract vulnerabilities.
- [SolidityGuard](https://github.com/alt-research2/SolidityGuard) - Solidity and EVM audit skill from AltLayer.
- [solskill](https://github.com/Cyfrin/solskill) - Cyfrin's secure-Solidity guardrails for coding agents.
- [Trail of Bits Skills](https://github.com/trailofbits/skills) - Claude Code plugin marketplace from Trail of Bits, including constant-time and zeroization audits.

## Benchmarks

- [Cybench](https://cybench.github.io/) - Professional CTF tasks for measuring the cyber capabilities of language model agents.
- [CyberGym](https://github.com/sunblaze-ucb/cybergym) - Large-scale evaluation of AI agents on real-world vulnerability analysis.
- [EVMbench](https://github.com/paradigmxyz/evmbench) - Paradigm and OpenAI benchmark for finding and exploiting smart contract bugs.
- [SCABench](https://github.com/scabench-org/scabench) - Framework for evaluating AI audit agents on recent real-world findings.

## Tools Agents Call

Deterministic analyzers that agents run to confirm or extend what they find.

- [Aderyn](https://github.com/Cyfrin/aderyn) - Rust-based Solidity static analyzer.
- [CodeQL](https://codeql.github.com/) - Query-based semantic code analysis behind GitHub code scanning.
- [Semgrep](https://semgrep.dev/) - Fast, pattern-based, multi-language static analysis.
- [Slither](https://github.com/crytic/slither) - The reference static analyzer for Solidity.
- [Wake](https://github.com/Ackee-Blockchain/wake) - Python framework combining static analysis, fuzzing, and a language server for Solidity.
- [Soloknuckle](https://github.com/z99wE/soloknuckle) - Local-first AI agent quality gate: staged-diff secret scanning, destructive-command safety checks, mutation testing, flaky-test detection; blocks a merge when the gate fails. Install: `npx soloknuckle check`.

## Reading

- [The Year Finding and Exploiting Bugs Became Cheap, and What to Do About It](https://blog.zksecurity.xyz/posts/the-year-finding-bugs-became-cheap/) - AI made finding and exploiting bugs cheap, including in cryptographic and zero-knowledge code, while validation and remediation stayed slow. How teams should adapt.
- [When LLM Review Cryptography Papers](https://blog.zksecurity.xyz/posts/llms-in-research/) - How Google Research used Gemini as an adversarial reviewer to find a bug in a SNARG construction.
- [Buttercup Is Now Open Source](https://blog.trailofbits.com/2025/08/08/buttercup-is-now-open-source/) - Trail of Bits on releasing its AI Cyber Challenge finalist system.
- [How I Used o3 to Find CVE-2025-37899](https://sean.heelan.io/2025/05/22/how-i-used-o3-to-find-cve-2025-37899-a-remote-zeroday-vulnerability-in-the-linux-kernels-smb-implementation/) - Sean Heelan finds a remote zero-day in the Linux kernel's SMB implementation with a frontier model.
- [Project Naptime](https://projectzero.google/2024/06/project-naptime.html) - Project Zero's framework for evaluating LLMs on offensive security research, which became Big Sleep.

## Related

- [DARPA AI Cyber Challenge](https://aicyberchallenge.com/) - The competition that pushed autonomous find-and-patch systems into the open.

## Contributing

Pull requests are welcome. An entry belongs here if it is an AI agent that does security engineering work: finding, validating, or fixing vulnerabilities. Tools that secure AI systems themselves belong in a different list. Keep descriptions short, factual, and free of marketing claims.
