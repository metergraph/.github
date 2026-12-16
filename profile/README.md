![MeterGraph](https://raw.githubusercontent.com/metergraph/.github/main/profile/cover.png)

## Would a cheaper model pass your evals?

Start with one request. The customer asked for five items. A cheaper model returned six. Both answers parse as JSON. A quantity check tells you whether the change is safe.

**[Run the CLI locally](https://github.com/metergraph/cli#run-your-first-eval)** · [Explore a sample workspace](https://app.metergraph.dev/v1/guest/try?entry=github_org&utm_source=github&utm_medium=referral&utm_campaign=github_org&utm_content=profile_demo) · [Create a workspace](https://app.metergraph.dev/v1/auth/signup?utm_source=github&utm_medium=referral&utm_campaign=github_org&utm_content=profile_signup)

### Start with MeterGraph CLI

```sh
git clone https://github.com/metergraph/cli.git
cd cli
npm run demo
```

Use Node 22 or newer. The saved responses run offline after checkout. No provider credentials required.

[Build an eval from a trace export](https://github.com/metergraph/cli/blob/main/docs/local.md#build-an-eval-from-your-own-traces) · [Train a billing classifier](https://github.com/metergraph/cli/tree/main/examples/billing)

### Try a research agent with Python

A competitor just made single sign-on free. Your research agent should flag it as **High** priority and cite the source. In this saved example, the faster model gets the priority right but drops the citation.

Use Python 3.11 or later. No API keys needed.

```sh
git clone https://github.com/metergraph/cascade-marmot.git
cd cascade-marmot
python3 - <<'PYTHON'
from marmot.ranker import comparison
print(comparison()['candidates']['fast']['checks'])
PYTHON
```

You’ll see `{'priority': True, 'citation': False}`. [Inspect the checks](https://github.com/metergraph/cascade-marmot/blob/main/marmot/ranker.py) or open **Rank competitive signals** in the [sample workspace](https://app.metergraph.dev/v1/guest/try?entry=github_org&utm_source=github&utm_medium=referral&utm_campaign=github_org&utm_content=profile_sample) to explore the same fictional app at scale.

### Try it on your own traces

- [Compare models locally with ezswap](https://github.com/metergraph/ezswap) · Replay an export or run the offline demo.
- [Connect your project](https://github.com/metergraph/cli#quickstart) · Sign in and verify your first trace with the MeterGraph CLI.
- [Instrument Python or TypeScript](https://github.com/metergraph/metergraphsdk) · Capture LLM usage in your app.
- [Self-host cost monitoring](https://github.com/metergraph/metergraph) · See spend by function with Docker Compose.
