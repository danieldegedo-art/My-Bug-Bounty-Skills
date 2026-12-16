# Dependencies (PyPI)

Python helper scripts in this repo — both the pulled `support/` tool packages and the skills' own `skills/<name>/scripts/` — rely on the third-party packages below. They are **not** vendored; install the groups you need. Everything else the scripts use is Python standard library or ships inside the repo.

Scanned with `ast` across all 358 `.py` files; grouped by purpose so you don't have to install the heavy ML stack just to run a web scanner. Versions are intentionally **unpinned** — install current compatible releases. A quick base install:

```bash
pip install -r requirements.txt          # core (light) set
# then add only the groups you need — see the per-group commands below
```

> **Native/system libraries:** a few wheels need OS packages or a non-PyPI source — `ssdeep` (libfuzzy), `yara-python` (libyara), and the RE framework **Triton** (see its note). These are called out in the tables.

## Core — HTTP / parsing / crypto (light; most web & recon scanners)

```bash
pip install requests urllib3 certifi httpx PyYAML cryptography PyJWT dnspython defusedxml
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `requests` | requests | `skills/ai-agent-redteam/scripts/agency_tool_fuzzer.py`; `skills/ai-agent-redteam/scripts/agent_redteam_harness.py`  (+25 more) |  |
| `urllib3` | urllib3 | `skills/recon-osint/scripts/subdomain_takeover.py` |  |
| `certifi` | certifi | `support/agentic-bug-hunter/bughunter/mcp/hackerone-mcp/server.py`; `support/agentic-bug-hunter/bughunter/tools/_spray_http_form.py`  (+5 more) |  |
| `httpx` | httpx | `skills/web-pentest/scripts/race_single_packet.py` |  |
| `yaml` | PyYAML | `skills/ai-agent-redteam/scripts/agent_redteam_harness.py`; `skills/cicd-supply-chain/scripts/malicious_action_scanner.py`  (+4 more) |  |
| `cryptography` | cryptography | `skills/crypto-analysis/scripts/jwt_forge.py`; `skills/crypto-analysis/scripts/rsa_attack.py`  (+1 more) |  |
| `jwt` | PyJWT | `skills/web-pentest/scripts/jwt_forge.py` |  |
| `dns` | dnspython | `skills/recon-osint/scripts/subdomain_takeover.py` |  |
| `defusedxml` | defusedxml | `skills/mobile-pentest-oc/scripts/manifest_attack_surface.py`; `skills/threat-hunting/scripts/evtx_hunt.py` |  |

## Binary analysis / reverse engineering / exploit dev

```bash
pip install capstone unicorn lief pefile pwntools z3-solver yara-python yara-x ssdeep python-tlsh
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `capstone` | capstone | `skills/reverse-engineering/scripts/antidebug_unhook.py`; `skills/reverse-engineering/scripts/string_decrypt_emu.py` |  |
| `unicorn` | unicorn | `skills/malware-analysis/scripts/auto_unpack.py`; `skills/reverse-engineering/scripts/string_decrypt_emu.py` | Unicorn CPU emulator (the `unicorn` project) |
| `lief` | lief | `skills/reverse-engineering/scripts/antidebug_unhook.py`; `skills/reverse-engineering/scripts/deflatten_triton.py`  (+2 more) |  |
| `pefile` | pefile | `skills/malware-analysis/scripts/auto_unpack.py`; `skills/malware-analysis/scripts/triage.py`  (+2 more) |  |
| `pwn` | pwntools | `skills/exploit-development/scripts/fmtstr_leak.py`; `skills/exploit-development/scripts/heap_fsop.py`  (+2 more) | imports as `pwn` |
| `z3` | z3-solver | `skills/vulnerability-analysis/scripts/path_conditions.py` | imports as `z3` |
| `triton` | —  (NOT the PyPI `triton`) | `skills/reverse-engineering/scripts/deflatten_triton.py` | RE dynamic-analysis framework **Triton** (Quarkslab). `pip install triton` installs the unrelated GPU compiler — install Triton from its own project/package instead. |
| `yara` | yara-python | `skills/malware-analysis/scripts/yara_gen.py` | imports as `yara`; bundles/needs libyara |
| `yara_x` | yara-x | `skills/malware-analysis/scripts/yara_gen.py` | imports as `yara_x` |
| `ssdeep` | ssdeep | `skills/malware-analysis/scripts/triage.py` | needs system libfuzzy (e.g. `apt install libfuzzy-dev`) |
| `tlsh` | python-tlsh | `skills/malware-analysis/scripts/triage.py` | imports as `tlsh` |

## Cloud / Active Directory / network

```bash
pip install boto3 botocore ldap3 impacket scapy
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `boto3` | boto3 | `skills/cicd-supply-chain/scripts/oidc_trust_auditor.py`; `skills/cloud-security/scripts/aws_privesc_enum.py`  (+1 more) |  |
| `botocore` | botocore | `skills/cloud-security/scripts/aws_privesc_enum.py`; `skills/cloud-security/scripts/oidc_trust_auditor.py` | usually pulled in by boto3 |
| `ldap3` | ldap3 | `skills/active-directory-attack/scripts/ad_recon.py` |  |
| `impacket` | impacket | `skills/network-attack/scripts/relay_target_finder.py` |  |
| `scapy` | scapy | `skills/malware-analysis/scripts/beacon_profiler.py`; `skills/network-attack/scripts/vlan_hop.py`  (+1 more) | raw sockets usually need root |

## AI / ML (model extraction, RAG, embeddings) — heavy

```bash
pip install numpy torch torchvision transformers sentence-transformers chromadb
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `numpy` | numpy | `skills/ai-security/scripts/model_extractor.py`; `skills/ai-security/scripts/rag_poisoner.py` |  |
| `torch` | torch | `skills/ai-security/scripts/model_extractor.py` | large (~GB); CUDA build optional |
| `torchvision` | torchvision | `skills/ai-security/scripts/model_extractor.py` |  |
| `transformers` | transformers | `skills/ai-security/scripts/model_extractor.py` |  |
| `sentence_transformers` | sentence-transformers | `skills/ai-security/scripts/rag_poisoner.py` | imports as `sentence_transformers` |
| `chromadb` | chromadb | `skills/ai-agent-redteam/scripts/memory_poison_minja.py` |  |

## LLM agent / autopilot layer (bughunter engine) — optional

```bash
pip install anthropic litellm ollama langchain-community langchain-core langchain-ollama langgraph
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `anthropic` | anthropic | `support/agentic-bug-hunter/bughunter/brain.py` |  |
| `litellm` | litellm | `support/agentic-bug-hunter/bughunter/brain.py` |  |
| `ollama` | ollama | `support/agentic-bug-hunter/bughunter/agent.py`; `support/agentic-bug-hunter/bughunter/brain.py` |  |
| `langchain_community` | langchain-community | `support/agentic-bug-hunter/bughunter/agent.py` |  |
| `langchain_core` | langchain-core | `support/agentic-bug-hunter/bughunter/agent.py` |  |
| `langchain_ollama` | langchain-ollama | `support/agentic-bug-hunter/bughunter/agent.py` |  |
| `langgraph` | langgraph | `support/agentic-bug-hunter/bughunter/agent.py` |  |

## Browser automation

```bash
pip install playwright
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `playwright` | playwright | `support/agentic-bug-hunter/bughunter/tools/dom_xss_harness.py` | run `playwright install chromium` for browsers (this cloud env pre-installs Chromium) |

## Mobile (APK/manifest analysis)

```bash
pip install androguard
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `androguard` | androguard | `skills/mobile-pentest-oc/scripts/manifest_attack_surface.py` |  |

## Forensics / reporting / imaging

```bash
pip install python-evtx Pillow openpyxl
```

| Import | PyPI package | Used by (examples) | Notes |
|---|---|---|---|
| `Evtx` | python-evtx | `skills/threat-hunting/scripts/evtx_hunt.py` | imports as `Evtx` |
| `PIL` | Pillow | `skills/ai-agent-redteam/scripts/indirect_injection_forge.py` | imports as `PIL` |
| `openpyxl` | openpyxl | `skills/osint-autopilot/scripts/build_xlsx.py` |  |

## Notes

- **`triton`** (used by `skills/reverse-engineering/scripts/deflatten_triton.py`) is the Quarkslab dynamic-analysis framework, which imports as `triton`. It is *not* the `triton` package on PyPI (an unrelated GPU compiler) — install it from the Triton project instead, or skip that one script.
- The Node helper scripts under `support/rea/scripts/` (`.mjs`) are **not** Python and are not covered here; they run under Node.js.
- `skills/vuln-chain-composer/scripts/generate_chain_poc.py` has a pre-existing syntax error in its source and only imports the standard library.
- This list documents what the scripts import; it does not install external **CLI** tools some skills shell out to (nmap, nuclei, subfinder, apktool, etc.).

