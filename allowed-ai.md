[OpenAI]: https://openai.com
[CodeQL]: https://codeql.github.com
[Sentry Seer]: https://sentry.io/product/seer/
[SourceryAI]: https://sourcery.ai/
[Codex]: https://openai.com/codex/
[CodeRabbitAI]: https://coderabbit.ai
[GraphiteAI]: https://graphite.dev
[Anthropic]: https://anthropic.com
[Grok 4]: https://docs.x.ai/docs/models/grok-4
[Branch Rulesets]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets

# Allowd AI Models and Uses in the System Repo

I have done extensive looking, research and testing. and made a few choices, we do not approve of the usage of current [OpenAI] Models on this codebase (with a handful of exceptions)


We will be impimenting a series of tests, which will be enforced via [Branch Rulesets]
The Tests are:
- Build
- Build and Integrate
- [CodeQL]

We will also be using AI in this repo itself, and they use models that have been tuned and are not covered by this policy
we will be using:
- [SourceryAI]
- [CoderabbitAI]
- [Sentry Seer]
- [GraphiteAI]

The OpenAI Exceptions are as follows 
- Code Completion
- default model in VSCode (for the soydevs among us)
- possible [Codex] (cloud hosted version) in the future