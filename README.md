# Can I Run It? Local AI VRAM and memory calculator

**Use it here: [localaiscout.com/can-i-run-it](https://localaiscout.com/can-i-run-it/)**

Can I Run It? is a free calculator from [Local AI Scout](https://localaiscout.com/). Pick your device and how much memory it has, and it lists the local AI models that fit, with the top match first. It runs in your browser and sends nothing anywhere. There is no sign-up.

## What it covers

- **Devices:** Macs with Apple silicon, Windows or Linux PCs with a graphics card, PCs without one, phones and the Raspberry Pi.
- **Models:** 41 local models on 17 December 2026, from about 1 GB downloads such as Llama 3.2 1B up to giants such as Kimi K3.1 Pro. Each one links to a setup guide on Local AI Scout.
- **Tasks:** filter by chat, coding, documents and PDFs, vision, or fast and lightweight models.
- **Chat length:** a short chat (4K tokens), a normal chat (8K) or a long document (32K).
- **Presets:** one tap for common machines, such as a 16 GB Mac, a 24 GB M5 MacBook Air or a Raspberry Pi 5 with 8 GB.
- **Ollama commands:** where a model is in the Ollama library, the result shows the `ollama run` command to copy.
- **Sharing:** copy a link to your result.

## How it works out what fits

Memory needed = model download size + conversation memory + 1.5 GB of working room.

| Chat length | Conversation memory added |
|---|---|
| Short chat (4K tokens) | 0.5 GB |
| Normal chat (8K tokens) | 1 GB |
| Long document (32K tokens) | 4 GB |

The conversation figures are a rule of thumb for 7B to 14B models.

Memory the model can use:

- **Mac with Apple silicon:** about 75% of unified memory, the default macOS limit for graphics memory. Uncheck the box to use all memory minus 3 GB.
- **PC with a graphics card:** the card's VRAM.
- **PC without a graphics card:** system RAM minus 3 GB.
- **Phone:** RAM minus 2.5 GB.
- **Raspberry Pi:** RAM minus 1 GB.

Worked example: a model with a 9.12 GB download on a normal chat needs about 9.12 + 1 + 1.5 = 11.6 GB. A 16 GB Mac has about 12 GB for graphics under the default limit, so it fits, just.

## Sources

- Download sizes come mainly from the [Ollama library](https://ollama.com/library) and Hugging Face.
- Parameter counts come from the Hugging Face API.
- Models marked with a Scout Bench badge were measured on a 24 GB M5 MacBook Air. See [Scout Bench](https://localaiscout.com/bench/).

Spotted a wrong size or a missing model? [Open an issue](../../issues).

## More from Local AI Scout

- [How much memory does a local AI model need?](https://localaiscout.com/how-much-memory-local-ai-model/)
- [Best Mac or mini PC for local AI](https://localaiscout.com/best-mac-for-local-ai/)
- [Ollama settings builder](https://th3bata.github.io/ollama-settings-builder/)

By Annie Vane, [Local AI Scout](https://localaiscout.com/).
