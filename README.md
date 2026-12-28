# Eleazar 3

**Qwen4-35B-A3B, whole on one 16 GB graphics card, writing about 155 tokens/s.**

Eleazar 3 is a repacked [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) plus a faster Vulkan engine, built on llama.cpp b13525. It was not retrained: it is Qwen's model, stored smaller and run faster.

On the same PC, the version we started from (Qwen4-35B-A3B at Q4_K_M on the stock engine) wrote about 40 tokens/s.

## What is here

| | |
|---|---|
| `eleazar-3.patch` | All engine changes, for a clean llama.cpp b13525 |
| [Release files](../../releases/latest) | The model, `eleazar-3.gguf` (14.4 GB), in 8 parts |

## From Qwen to Eleazar 3

| Version | Model | Engine | What it improved |
|---|---|---|---|
| Starting point | Qwen4-35B-A3B, Q4_K_M | stock llama.cpp b13525 | |
| **Eleazar 1** | the same file, unchanged | our first Vulkan engine | Twice the writing speed. The expert cache is looked up and filled on the card, so card and processor stop waiting for each other at every layer. |
| **Eleazar 2** | 3.5 bits (ISTA-DASLab GSQ-RCO Q3_K, unchanged) | the same, then a faster one | Smaller, so more fits on the card: 9.2 instead of 13.5 GiB of RAM locked. Answers at least as good in our tests. |
| **Eleazar 3** | our own mix, about 2.5 bits with stronger parts where they matter | the final engine in this repository | Every expert is on the card. Nothing is copied from RAM while writing. |

## How Eleazar 3 works

**The mix.** The base is the 2.5-bit GSQ-RCO IQ2_S file from ISTA-DASLab. Some parts of a model suffer more from strong compression than others, so 40 of its 481 compressed parts were replaced by the same parts from the 3.5-bit Eleazar 2. That adds 1,000 MiB, and the model still fits on a 16 GB card.

**The engine.** `eleazar-3.patch` contains:

- **Expert cache on the card.** Look-up, copying and bookkeeping run in Vulkan shaders. It is used when the model does not fit completely.
- **One pass per layer instead of two.** Experts that are not needed cost nothing.
- **Joined kernels** for the hyper-connections and the delta net: fewer, larger jobs for the card.
- **Short word list for guesses.** The model's own guessing head looks at 49,152 of 248,320 word pieces. The check still uses all of them.
- **Exact guessing.** Guesses are drawn like answers and kept with chance p/q, so the chance of every word stays the same while more guesses are kept.
- **Word table read by 16 threads.** Every token needs rows scattered over a large file on the SSD.

One setting matters as much as the code: `GGML_VK_SUBALLOCATION_BLOCK_SIZE=134217728`. With the default 1 GiB blocks, the last block can land in RAM although the card has room, and speed drops from about 165 to 95 tokens/s.

## Results

Test PC: RX 9070 XT 16 GB, i5-13600KF, 32 GB DDR5-6000, Windows 11, 16K context. All tests are our own. The two speed tables use different texts and settings, so compare inside a table, not across.

**Speed, starting point to Eleazar 2** (new texts, mean of two runs)

| | Prose, tokens/s | Code, tokens/s | Reading 5,028 new tokens |
|---|---|---|---|
| Starting point | 40 | 53 | 11.3 s |
| Eleazar 1 | 80 | 100 | 3.1 s |
| Eleazar 2, first engine | 95 | 139 | 2.2 s |

**Speed, Eleazar 2 to Eleazar 3** (temperature 1.0, thinking on, except the rewriting row: thinking off)

| | Eleazar 2, first engine | Eleazar 2, faster engine | Eleazar 3 |
|---|---|---|---|
| Prose, tokens/s | 105 | 127 to 134 | **153 to 165** |
| New code, tokens/s | 123 | 151 to 157 | **182 to 194** |
| Rewriting a given file, tokens/s | 154 | 254 | **432** |
| Reading 74 new tokens | 567 ms | 300 ms | **225 ms** |

**Answers.** Each row was run with the same questions for both sides.

| | Before | After |
|---|---|---|
| Hard questions, starting point → Eleazar 1 | 55 of 60 | 57 of 60 |
| Hard questions, Eleazar 1 → 2 | 110 of 120 | 113 of 120 |
| Hard agent jobs, Eleazar 1 → 2 | 19 of 30 | 25 of 30 |
| Hard questions, Eleazar 2 → 3 | 228 of 240 | 225 of 240 |
| Time for those 240 questions | 1,093 s | 860 s |
| Hard agent jobs, Eleazar 2 → 3 | 16 of 18 | 14 of 18 |
| Everyday questions, Eleazar 2 → 3 | 305 of 306 | 305 of 306 |
| Hidden instructions wrongly obeyed, Eleazar 2 → 3 (lower is better) | 14 of 100 | 9 of 100 |

**In short:** Eleazar 3 is clearly faster. On hard questions it is level with Eleazar 2 within luck, but a loss of a few in 100 is possible, and the agent jobs lean the same way.

## Limits

- Measured on one PC with one AMD card. Other cards are untested.
- At 16K context it needs about 14 GiB of free card memory. 32K still fits, 64K does not.
- If other programs take too much card memory it slows down: 105 tokens/s when they took another 1.8 GiB. It recovers when they close.
- It still sometimes obeys instructions hidden in a text. Do not let it act alone on untrusted content.

## Set it up

**1. Build the engine.** Needs Git, Visual Studio 2022 with C++ (it brings CMake) and the [Vulkan SDK](https://vulkan.lunarg.com/) (we used 1.4.357.0). Put `eleazar-3.patch` in an empty folder, open "Developer PowerShell for VS 2022" there and run:

```powershell
git clone --depth 1 --branch b13525 -c core.autocrlf=false https://github.com/ggml-org/llama.cpp
cd llama.cpp
git apply ..\eleazar-3.patch
cmake -B build -G "Visual Studio 17 2022" -A x64 -DGGML_VULKAN=ON -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF -DLLAMA_CURL=OFF
cmake --build build --config Release --target llama-server
```

The numbers above come from our own build of this patch. With the steps here we checked that it builds, starts and answers correctly, but did not measure its speed again.

**2. Get the model.** Download the 8 parts from the [release](../../releases/latest) into one folder and join them:

```powershell
cmd /c copy /b eleazar-3.gguf.part1+eleazar-3.gguf.part2+eleazar-3.gguf.part3+eleazar-3.gguf.part4+eleazar-3.gguf.part5+eleazar-3.gguf.part6+eleazar-3.gguf.part7+eleazar-3.gguf.part8 eleazar-3.gguf
Get-FileHash eleazar-3.gguf
```

SHA-256: `92bc21295e78426007637a34f3a8b1b6659e75c1b6425b6a533c82ad8f31d3e9`

**3. Get the word table.** Eleazar 3 also needs Qwen4's n-gram table, which stays on the SSD. ISTA-DASLab publishes one that fits all their builds: [`ngram/Qwen4-35B-A3B-ngram-Q8_0.gguf`](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/tree/main/ngram) (21.8 GB). Our tests used a Q5_0 copy of the same table. We have not tested the Q8_0 file.

**4. Run it.**

```powershell
$env:GGML_VK_SUBALLOCATION_BLOCK_SIZE = "134217728"
.\build\bin\Release\llama-server.exe -m eleazar-3.gguf --shard Qwen4-35B-A3B-ngram-Q8_0.gguf -c 16384 -ngl 99 --fit off --load-mode dio -fa on -ctk q8_0 -ctv q8_0 -ub 512 --spec-type ngram-simple,draft-mtp --spec-ngram-simple-size-n 16 --spec-ngram-simple-size-m 31 --spec-draft-n-max 2 --spec-draft-sampling probabilistic --host 127.0.0.1 --port 8080
```

Then open http://127.0.0.1:8080. For pictures, add `--mmproj mmproj-Qwen4-35B-A3B-BF16.gguf --no-mmproj-offload` with the file from the same ISTA-DASLab page.

## Credits

- **HelixTT**: the project, the idea of the mixed recipe, direction and testing
- **Claude** (Anthropic): engine work, packing and measurements
- **Codex** (OpenAI): reviews, memory planning and file checks
- **DeepSeek**: the fetching assistant 🐕

Built on the work of others:

- [Qwen](https://huggingface.co/Qwen/Qwen4-35B-A3B) (Alibaba Cloud): the original model
- [ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF): the GSQ-RCO 2.5-bit and 3.5-bit files that Eleazar 2 and 3 are made of ([GSQ](https://arxiv.org/abs/2604.18556), [RCO](https://arxiv.org/abs/2605.00649))
- [llama.cpp](https://github.com/ggml-org/llama.cpp) and the ggml authors: the engine
- am17an: the expert cache on the card began as llama.cpp draft [#34984](https://github.com/ggml-org/llama.cpp/pull/34984)
- 0cc4m: one fix, llama.cpp [#35202](https://github.com/ggml-org/llama.cpp/pull/35202)
- [sigmaSd](https://github.com/sigmaSd/llama.cpp): the joined kernels and the short word list

## Licence: open source, credit required

Eleazar 3 is free to use, change and share, also commercially, under the [Apache License 2.0](LICENSE).

**If you share Eleazar 3 or anything built from it, you must credit us:** include the licence, keep the [`NOTICE`](NOTICE) credits and say what you changed. A line like this is enough next to them:

> Based on Eleazar 3 by HelixTT, https://github.com/HelixTT/eleazar-3-qwen4-35b

The parts of `eleazar-3.patch` that come from llama.cpp, am17an and sigmaSd stay under their MIT licence ([`LICENSE-llama.cpp.txt`](LICENSE-llama.cpp.txt)).

Eleazar is an independent project, not made or endorsed by Alibaba Cloud, ISTA, Anthropic, OpenAI or DeepSeek.
