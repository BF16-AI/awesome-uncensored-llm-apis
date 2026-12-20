# Contributing to Awesome Uncensored LLM APIs

Pull requests adding new providers, correcting stale capabilities or URLs, documenting client troubleshooting fixes, or improving the benchmark notebook are welcome from anyone—including engineers from competing providers.

Because this repository is maintained by **BF16 Team**, we hold every entry (including our own) to the same verifiable, vendor-neutral standards below.

## Guidelines for Adding or Updating a Provider

1. **Verifiable official links only**
   - Every provider row must include working (`HTTP 200`) canonical links to its official site, pricing/docs page, and privacy or data-handling policy.
   - Link to specific documentation pages when available (for example, a dedicated data-retention or ZDR page rather than only a marketing homepage).

2. **No fabricated numbers or unsupported claims**
   - Quote exact model IDs, context windows, or prices only when directly verifiable from a public unauthenticated API or official pricing page.
   - If pricing varies by model, tier, or upstream host and cannot be summarized accurately in one cell, write `See live pricing` and link the official pricing page.
   - Cite actual retention terms from the provider's legal/privacy documentation (including operational metadata or billing-record retention where applicable) instead of using vague blanket claims.

3. **Include honest trade-offs**
   - Every provider—including `bf16.ai`—has real trade-offs (catalog size, concurrency limits, cold starts, context caps, subscription tiers, or variable upstream routing).
   - Entries that read like marketing copy without concrete trade-offs will be edited or asked for revisions before merge.

4. **Clean links only (no tracking or spam)**
   - Do not include tracking query parameters (such as campaign tags), referral links, URL shorteners, or affiliate URLs anywhere in PR diffs.

5. **Disclose affiliation in the PR description**
   - Maintainers and vendor employees are encouraged to submit factual corrections for their own services—simply state your affiliation in the PR description for transparency.

## Guidelines for Notebook Contributions (`notebooks/benchmark_your_prompt.ipynb`)

- Keep the notebook **provider-agnostic**: any OpenAI-compatible `/v1/chat/completions` endpoint must work out of the box.
- **Never commit API keys or secrets.** Read credentials only from environment variables or Google Colab Secrets (`google.colab.userdata`).
- Clear cell outputs before committing so diffs stay clean and reviewable.
- Verify that:
  - The notebook is valid JSON (`python3 -m json.tool notebooks/benchmark_your_prompt.ipynb > /dev/null`).
  - All code cells compile cleanly (`py_compile`).
  - The offline mock benchmark mode (`DRY_RUN_MOCK = True`) runs end-to-end and generates valid Markdown and CSV output without making network calls.

## Pull Request Checklist

- [ ] All newly added or edited URLs return `HTTP 200` (or `302` for persistent DOIs).
- [ ] No tracking query parameters, referral codes, or hardcoded API keys.
- [ ] Strengths and trade-offs are both stated neutrally and backed by official docs.
- [ ] Affiliation disclosed in the PR description (if applicable).
