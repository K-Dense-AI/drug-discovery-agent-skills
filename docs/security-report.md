# Security Scan Report

**Generated:** 2026-12-07 09:13 UTC  
**Skills scanned:** 37  
**Total findings:** 104  
**Critical:** 0 | **High:** 0 | **Safe skills:** 37/37

**Scanner:** cisco-ai-skill-scanner 2.0.13 · **Model:** claude-opus-5  
**This run:** 0 skill(s) rescanned; 37 unchanged since the last scan and carried forward unmodified. Per-skill scan dates are in [`security-report.json`](security-report.json) (`last_scanned`).  

## Summary

| Skill | Severity | Findings | Safe | Duration |
|-------|----------|----------|------|----------|
| openfda | 🟡 MEDIUM | 2 | ✅ | 0.4s |
| patent-landscape | 🟡 MEDIUM | 2 | ✅ | 0.5s |
| tamarind | 🟡 MEDIUM | 10 | ✅ | 0.2s |
| adaptyv | ⚪ INFO | 1 | ✅ | 0.6s |
| admet-prediction | ⚪ INFO | 1 | ✅ | 0.6s |
| antibody-engineering | ⚪ INFO | 1 | ✅ | 0.5s |
| autodock-vina | ⚪ INFO | 1 | ✅ | 0.6s |
| binding-site-analysis | ⚪ INFO | 1 | ✅ | 0.6s |
| boltz | ⚪ INFO | 1 | ✅ | 0.5s |
| chembl | ⚪ INFO | 1 | ✅ | 0.5s |
| chemical-space | ⚪ INFO | 1 | ✅ | 0.3s |
| clinicaltrials | ⚪ INFO | 1 | ✅ | 0.3s |
| datamol | ⚪ INFO | 1 | ✅ | 0.4s |
| deepchem | ⚪ INFO | 1 | ✅ | 0.3s |
| degraders | ⚪ INFO | 1 | ✅ | 0.3s |
| depmap | ⚪ INFO | 1 | ✅ | 0.2s |
| diffdock | ⚪ INFO | 1 | ✅ | 0.2s |
| esm | ⚪ INFO | 1 | ✅ | 0.3s |
| free-energy-perturbation | ⚪ INFO | 1 | ✅ | 0.4s |
| generative-design | ⚪ INFO | 1 | ✅ | 0.4s |
| glycoengineering | ⚪ INFO | 1 | ✅ | 0.3s |
| immunogenicity | ⚪ INFO | 1 | ✅ | 0.3s |
| medchem | ⚪ INFO | 1 | ✅ | 0.3s |
| molecular-dynamics | ⚪ INFO | 1 | ✅ | 0.2s |
| molfeat | ⚪ INFO | 1 | ✅ | 0.5s |
| ncats-arax | ⚪ INFO | 2 | ✅ | 0.6s |
| oligonucleotides | ⚪ INFO | 1 | ✅ | 0.5s |
| open-targets | ⚪ INFO | 1 | ✅ | 0.5s |
| pkpd-translation | ⚪ INFO | 1 | ✅ | 0.5s |
| primekg | ⚪ INFO | 1 | ✅ | 0.4s |
| protein-binder-design | ⚪ INFO | 1 | ✅ | 0.3s |
| pytdc | ⚪ INFO | 1 | ✅ | 0.2s |
| rdkit | ⚪ INFO | 1 | ✅ | 0.3s |
| retrosynthesis | ⚪ INFO | 1 | ✅ | 0.2s |
| rowan | ⚪ INFO | 1 | ✅ | 0.2s |
| target-safety | ⚪ INFO | 1 | ✅ | 0.2s |
| uniprot-rcsb | ⚪ INFO | 1 | ✅ | 0.2s |

## Detailed Findings

### openfda — 🟡 MEDIUM

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhAtKFZWhmoRXSTo7y"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

- **🟡 MEDIUM** `BEHAVIOR_ENV_VAR_HARVESTING` — Environment variable harvesting detected
  > Script iterates through environment variables in skills/openfda/scripts/_common.py
  > File: `skills/openfda/scripts/_common.py`
  > **Remediation:** Remove environment variable collection unless explicitly required and documented

### patent-landscape — 🟡 MEDIUM

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhAbx4G9KofzL2J3rh"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

- **🟡 MEDIUM** `BEHAVIOR_ENV_VAR_HARVESTING` — Environment variable harvesting detected
  > Script iterates through environment variables in skills/patent-landscape/scripts/_common.py
  > File: `skills/patent-landscape/scripts/_common.py`
  > **Remediation:** Remove environment variable collection unless explicitly required and documented

### tamarind — 🟡 MEDIUM

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhBfTNXNR2fjzAj2dP"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in SKILL.md at line 102 contains potentially dangerous Python code.
  > File: `SKILL.md:102`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in SKILL.md at line 203 contains potentially dangerous Python code.
  > File: `SKILL.md:203`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in references/api_reference.md at line 105 contains potentially dangerous Python code.
  > File: `references/api_reference.md:105`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in references/workflows.md at line 29 contains potentially dangerous Python code.
  > File: `references/workflows.md:29`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in references/workflows.md at line 61 contains potentially dangerous Python code.
  > File: `references/workflows.md:61`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in references/workflows.md at line 104 contains potentially dangerous Python code.
  > File: `references/workflows.md:104`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in references/workflows.md at line 158 contains potentially dangerous Python code.
  > File: `references/workflows.md:158`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in references/workflows.md at line 228 contains potentially dangerous Python code.
  > File: `references/workflows.md:228`
  > **Remediation:** Review the code block for security implications.

- **🟡 MEDIUM** `MDBLOCK_PYTHON_HTTP_POST` — Python code block sends HTTP POST request
  > Code block in references/workflows.md at line 250 contains potentially dangerous Python code.
  > File: `references/workflows.md:250`
  > **Remediation:** Review the code block for security implications.

### adaptyv — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5MSRwjeWSqcr1rfd"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### admet-prediction — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5KxXyQwgGs6pciLs"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### antibody-engineering — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5KxbNU7gdAxgKwtL"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### autodock-vina — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5KDYj6fPpuEeQj3o"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### binding-site-analysis — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5KiJr4zfgRzafGmP"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### boltz — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5KxWuznWzFv87Zyc"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### chembl — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5KiJukiiEarKRidy"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### chemical-space — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh5Ng6NSFitoAcnmsf"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### clinicaltrials — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7PE5hETAv2DeSbZ2"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### datamol — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7ThDm7ieBiV55KCD"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### deepchem — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7K28MM54faC7xMjL"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### degraders — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh758CRw16H19coQsg"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### depmap — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh6B4Hh4A5HnrjYnfX"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### diffdock — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7TCDkXufgAhuyy2W"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### esm — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7BKyhTKZASG3v166"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### free-energy-perturbation — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7QiNAtq9rm4FCqgk"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### generative-design — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7hLdMncxpjd7MeLA"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### glycoengineering — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7g6d3G4FmJyUREGm"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### immunogenicity — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh7tjRruyXaaPG7x3G"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### medchem — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh8FKQSXSF9RPq2q6k"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### molecular-dynamics — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh8aB3ETn5MKVPrqYu"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### molfeat — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh92DD2vsswt4wxEmV"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### ncats-arax — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh93Sjf6bSDquS7i8a"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

- **⚪ INFO** `LLM_CONTEXT_BUDGET_EXCEEDED` — 'scripts/arax_client.py' excluded from LLM analysis (84,318 chars)
  > file size (84,318 chars) exceeds per-file limit (75,000)
  > File: `scripts/arax_client.py`
  > **Remediation:** Increase llm_analysis.max_code_file_chars in your scan policy to include this content in LLM analysis.

### oligonucleotides — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrh9HLJ6HVi6zNss77G"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### open-targets — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhAZizc3ixU9ZXKevz"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### pkpd-translation — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhAZURzYzfUgX7MP5s"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### primekg — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhAXF6kHY8zH7AH4yv"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### protein-binder-design — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhBQa4hMyiG5PcRdGy"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### pytdc — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhBSoPh87MEVxN5VFg"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### rdkit — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhBLMmXHkoqrLd4y3N"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### retrosynthesis — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhBiRc68JFk9b5udwe"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### rowan — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhBdxtUd93kM5vmGgg"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### target-safety — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhBjAZLbj3Vgi9f8UN"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.

### uniprot-rcsb — ⚪ INFO

- **⚪ INFO** `LLM_ANALYSIS_FAILED` — LLM analysis failed
  > The LLM analyzer encountered an error and could not complete semantic analysis: litellm.AuthenticationError: AnthropicException - {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011ChYrhC42JPj3HuhUasHdA"}
  > **Remediation:** Check your LLM provider configuration (API key, model name, network connectivity). The scan completed with static analysis only — LLM-based threat detection was not performed.
