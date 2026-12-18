---
title: Power Usage of Large Language Models in LLM Assisted Coding
# Started 2026-12-04
date: 2026-12-18
comments: true
categories:
  - AI
  - LLM
---

The energy consumption of Large Language Models is a topic that's
generally not very well understood among the general public.

We often hear that AI uses a lot of electricity.  
But how much is *a lot*?  
How does it compare with other activities?  

I'd like to put some numbers to those questions, and more importantly,
into perspective; in a (mostly) apolitical manner.

My hope is that with a better understanding of the subject, people
will be able to make more informed, responsible decisions about
what's right for them.

This is a distillation of my knowledge of the topic, as well as the result of 
some extra research.

!!! note "This took many days to compile."

    Probably 30-45h of time spent.<br/>
    I hope it proves useful.

There's going to be some fun here; from measuring power draw at the wall, to
pulling GPU numbers from inference providers. Stay tuned.

But first, it's important to understand some background- what's actually going on?  
I'll try to keep it relatively simple.

<!-- more -->

## Prefill and Decode

!!! tip "An LLM request runs in two phases."

    - Prefill: Processing the incoming prompt.
    - Decode: Generating the output token by token.

<figure markdown="span">
  ![LLM power usage claims](./assets/llm-power-usage-claims.avif)
  <figcaption>Green 🟢 prefill.<br>Red 🔴 decode.</figcaption>
</figure>

They run at different speeds, putting different load on hardware, so we'll
measure them separately.

### Prefill

!!! info "a.k.a. `Prompt Processing`"

This is the model reading your whole prompt before answering.  
Basically all the work before the first token is output.  

- It builds the `KV cache`, basically your 'saved state' for the prompt.
- Time grows with prompt length (naturally).

### Decode

The model writes the answer, one token at a time.

- It reads the `KV cache`, long prompts make decode slower.
- Time grows with answer length (naturally).

### Cache Hits

!!! note "When I use LLMs; I typically achieve a ~98% cache hit ratio."

    What this means is that on average, ~98% of tokens have *already* been prefilled.

<figure markdown="span">
  ![Cache hit](./assets/cache-hit.avif)
  <figcaption>Blue 🔵 (KV) cache hit.<br>When 🟢 is prefilled, 🔵 is reused from cache, basically for free.</figcaption>
</figure>

To illustrate in numbers:

| 128K prompt | Time Taken | Relative Power Draw |
| ----------- | ---------- | ------------------- |
| Cold        | 26.7 s     | 100%                |
| Warm        | ~0.6 s     | ~2%                 |

Typical LLM request is the `warm` case.

What this means in practice, is all the power usage (and time) tends to go
on the `decode` 🟢 side when doing LLM assisted work.

## Power Draw of Local Inference

### Baseline Power Draw

```
          ▗▄▄▄       ▗▄▄▄▄    ▄▄▄▖             sewer@desktop
          ▜███▙       ▜███▙  ▟███▛             -------------
           ▜███▙       ▜███▙▟███▛              OS: NixOS 26.11 (Zokor) x86_64
            ▜███▙       ▜██████▛               
     ▟█████████████████▙ ▜████▛     ▟▙         Kernel: Linux 7.3.5
    ▟███████████████████▙ ▜███▙    ▟██▙        Uptime: 5 mins
           ▄▄▄▄▖           ▜███▙  ▟███▛        
          ▟███▛             ▜██▛ ▟███▛         Shell: zsh 5.9.2
         ▟███▛               ▜▛ ▟███▛          Display: 7680x2160 @ 1.5x in 57", 240 Hz [External]
▟███████████▛                  ▟██████████▙    Window Manager: Hyprland 0.57.2 (Wayland)
▜██████████▛                  ▟███████████▛    
      ▟███▛ ▟▙               ▟███▛             CPU: AMD Ryzen 9 9950X3D (32) @ 5.76 GHz
     ▟███▛ ▟██▙             ▟███▛              GPU: NVIDIA GeForce RTX 5080 [Discrete]
    ▟███▛  ▜███▙           ▝▀▀▀▀               
    ▜██▛    ▜███▙ ▜██████████████████▛         Memory: 12.91 GiB / 91.93 GiB (14%)
     ▜▛     ▟████▙ ▜████████████████▛          Swap: 0 B / 112.00 GiB (0%)
           ▟██████▙         ▜███▙              Disk (/): 2.28 TiB / 3.30 TiB (69%) - btrfs
          ▟███▛▜███▙         ▜███▙             
         ▟███▛  ▜███▙         ▜███▙            
         ▝▀▀▀    ▀▀▀▀▘         ▀▀▀▘            
```

PS. If you're curious why I have so much RAM- it's for science ✨.  
The other blog posts might give you an idea- (processing >1TB of textures).

| PC              | Power Draw | Notes                                 |
| --------------- | ---------- | ------------------------------------- |
| NixOS Idle      | 120W       | RGB Off, how I run day-to-day         |
| NixOS Idle      | 130W       | RGB On, for fair compare with Windows |
| Windows 11 Idle | 148W       | RGB On, Win11 26H2                    |

<figure markdown="span">
  ![Power meter at the wall]{ width="400" }
  <figcaption>Measured at the wall; of course.</figcaption>
</figure>

Wall power figures eyeballed due to fluctuation; I wish I had a way to log them.  
(Probably could with a camera, and OCR, but I'll pass for now.)

### Test Setup

Shared by both runtimes:

- NVIDIA driver: `615.78.08`
    - GPU Power obtained by probing `nvidia-smi` at high frequency.
- Request
    - One cold request
    - Prompt below

#### llama.cpp

- Build `12994` (`1.1.1-dev`, commit `c3e91d61a`)
    - CUDA 12.8 runtime
- Max 1,500 generated output tokens
- Command line (`llama-server`)
    - Shared by all models, with `-c` (context) set to `16384` or `131072`:

        ```
        --host 127.0.0.1 --port 18990 -np 1 -c 16384 -t 16 -fa auto
        -ctk q8_0 -ctv q8_0 -fit off --reasoning off --cache-ram 0
        --no-context-shift
        ```

    - Ornith 1.5 9B adds:

        ```
        --gpu-layers all
        ```

    - Qwen4 adds:

        ```
        --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU
        --gpu-layers all --cpu-moe --moe-cache-mib 6144
        --spec-type draft-mtp --spec-draft-n-max 2 -ub 2048
        ```

        These were the optimal settings on my hardware after some tuning.

#### Basalt

!!! info "Basalt is an inference engine specifically tuned for RTX5000 (Blackwell) cards."

    Basalt is included to illustrate the importance of hardware-specific
    kernel optimisation when running inference.

- [Basalt] `0.7.3`, prebuilt Linux x64 release
- `Qwen4-35B-A3B-NVFP4.basalt` (32 GiB), from [jesdga/Qwen4-35B-A3B-Basalt]
- Max 1,500 generated output tokens.
- Command line (`basalt serve`), with `--max-context` set to `16384` or `131072`:

    ```
    --kv int8 --max-context 16384 --ple-io direct
    ```

!!! info "Test prompt: write a C# Snake game"

    Need something simple all models can one-shot :P

    ```text
    Write a complete runnable C# Snake game as one Program.cs targeting .NET 8.
    Use only the standard library. Make it a terminal game with arrow keys or WASD,
    fixed ticks, score, food that never spawns on the snake, wall and self collision,
    and clean quit on Escape or Q. Prevent direct reversal and allow moving into the
    vacating tail cell on non-growth moves. Keep logic separate from rendering.
    Support --self-test: verify movement, eating/growing, wall and self collisions,
    and vacating-tail behavior without using the terminal UI. Return only code.

    Synthetic build log follows. Ignore its contents; it is here for load testing.
    {log}
    End of log. Output the complete Program.cs now, within 220 lines.
    ```

### Qwen 4 35B-A3B

!!! note "This model released today."

    SOTA for local inference, so going with this.

!!! info "Tested with Unsloth quants of [Qwen4-35B-A3B]"

    - `UD-Q4_K_M`
    - `UD-IQ2_XS`

!!! note "These don't fit on my GPU!"

    There's some swapping going on to/from system RAM with the 'experts'.

#### UD-Q4_K_M

| Context | Stage            | Wall Power | GPU Only | Time   | Energy   | Relative |
| ------- | ---------------- | ---------- | -------- | ------ | -------- | -------- |
| 16K     | Prefill (cold)   | 280 W      | 135 W    | 7.7 s  | 0.60 Wh  | -        |
| 16K     | Prefill (cached) | -          | -        | 0.66 s | ~0.05 Wh | ~3.8%    |
| 16K     | Decode           | 300 W      | 139 W    | 15.4 s | 1.28 Wh  | 96.2%    |
| 128K    | Prefill (cold)   | 305 W      | 153 W    | 61.2 s | 5.18 Wh  | -        |
| 128K    | Prefill (cached) | -          | -        | 1.87 s | ~0.16 Wh | ~7.8%    |
| 128K    | Decode           | 290 W      | 137 W    | 23.2 s | 1.87 Wh  | 92.2%    |

| Context | Stage   | Speed       | Energy per 1K tokens |
| ------- | ------- | ----------- | -------------------- |
| 16K     | Prefill | 1,923 tok/s | 0.040 Wh             |
| 16K     | Decode  | 97.6 tok/s  | 0.85 Wh              |
| 128K    | Prefill | 2,118 tok/s | 0.040 Wh             |
| 128K    | Decode  | 64.5 tok/s  | 1.25 Wh              |

#### UD-IQ2_XS

| Context | Stage            | Wall Power | GPU Only | Time   | Energy   | Relative |
| ------- | ---------------- | ---------- | -------- | ------ | -------- | -------- |
| 16K     | Prefill (cold)   | 320 W      | 154 W    | 5.5 s  | 0.49 Wh  | -        |
| 16K     | Prefill (cached) | -          | -        | 0.30 s | ~0.03 Wh | ~3.1%    |
| 16K     | Decode           | 340 W      | 176 W    | 8.8 s  | 0.83 Wh  | 96.9%    |
| 128K    | Prefill (cold)   | 330-340 W  | 186 W    | 44.9 s | 4.18 Wh  | -        |
| 128K    | Prefill (cached) | -          | -        | 1.16 s | ~0.11 Wh | ~7.6%    |
| 128K    | Decode           | 330 W      | 171 W    | 14.3 s | 1.31 Wh  | 92.4%    |

| Context | Stage   | Speed       | Energy per 1K tokens |
| ------- | ------- | ----------- | -------------------- |
| 16K     | Prefill | 2,720 tok/s | 0.033 Wh             |
| 16K     | Decode  | 170.0 tok/s | 0.55 Wh              |
| 128K    | Prefill | 2,887 tok/s | 0.032 Wh             |
| 128K    | Decode  | 104.6 tok/s | 0.88 Wh              |

#### NVFP4 on Basalt

| Context | Stage            | Wall Power | GPU Only | Time   | Energy   | Relative |
| ------- | ---------------- | ---------- | -------- | ------ | -------- | -------- |
| 16K     | Prefill (cold)   | 450-490 W  | -        | 0.77 s | ~0.10 Wh | -        |
| 16K     | Prefill (cached) | -          | -        | 0.09 s | ~0.01 Wh | ~2.4%    |
| 16K     | Decode           | 420 W      | 191 W    | 3.51 s | 0.41 Wh  | 97.6%    |
| 128K    | Prefill (cold)   | 490 W      | 317 W    | 6.64 s | 0.90 Wh  | -        |
| 128K    | Prefill (cached) | -          | -        | 0.11 s | ~0.01 Wh | ~2.2%    |
| 128K    | Decode           | 410 W      | 196 W    | 3.90 s | 0.44 Wh  | 97.8%    |

| Context | Stage   | Speed        | Energy per 1K tokens |
| ------- | ------- | ------------ | -------------------- |
| 16K     | Prefill | 19,388 tok/s | 0.007 Wh             |
| 16K     | Decode  | 426.9 tok/s  | 0.27 Wh              |
| 128K    | Prefill | 19,502 tok/s | 0.007 Wh             |
| 128K    | Decode  | 384.8 tok/s  | 0.30 Wh              |

### Ornith 1.5 9B

!!! note "Tested with [Ornith 1.5 9B] `Q4_K_M`"

    This model fits fully on the GPU.

| Context | Stage            | Wall Power | GPU Only | Time   | Energy   | Relative |
| ------- | ---------------- | ---------- | -------- | ------ | -------- | -------- |
| 16K     | Prefill (cold)   | 477 W      | 291 W    | 2.1 s  | 0.28 Wh  | -        |
| 16K     | Prefill (cached) | -          | -        | 0.09 s | ~0.01 Wh | ~0.8%    |
| 16K     | Decode           | 440 W      | 290 W    | 12.2 s | 1.49 Wh  | 99.2%    |
| 128K    | Prefill (cold)   | 507 W      | 345 W    | 26.7 s | 3.76 Wh  | -        |
| 128K    | Prefill (cached) | -          | -        | ~0.6 s | ~0.08 Wh | ~3.2%    |
| 128K    | Decode           | 482 W      | 331 W    | 18.1 s | 2.43 Wh  | 96.8%    |

| Context | Stage   | Speed       | Energy per 1K tokens |
| ------- | ------- | ----------- | -------------------- |
| 16K     | Prefill | 6,921 tok/s | 0.019 Wh             |
| 16K     | Decode  | 121.8 tok/s | 0.99 Wh              |
| 128K    | Prefill | 4,851 tok/s | 0.029 Wh             |
| 128K    | Decode  | 79.9 tok/s  | 1.62 Wh              |

## Power Draw of Cloud Inference

!!! note "Not too many inference providers provide energy usage information"

    [NeuralWatt] *is one of the very few providers that does*.  
    So we'll be using them as a reference.

NeuralWatt serves models on a mix of SGLang, vLLM and Dynamo; whichever
serves a model most efficiently.  
Very much public off the shelf stuff.

They measure energy usage by probing the GPUs in the same way I did;
see their [Energy Methodology].

### How NeuralWatt Reports Energy

Energy use is reported as part of API response:

```json
{
  // "id", "object", "created", "model" ...
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "```csharp\nusing System;\n..." // 6,424 chars of C#
      },
      "finish_reason": "length" // hit max_tokens
    }
  ],
  "usage": {
    "prompt_tokens": 13238,
    "completion_tokens": 1482,
    "prompt_tokens_details": {
      "cached_tokens": 12800 // 97% cache hit
    }
  },
  "energy": {
    "energy_joules": 309.43,
    "energy_kwh": 8.5953e-05,
    "avg_power_watts": 1393.2,
    "duration_seconds": 3.343,
    "attribution_method": "counter_exact_token_pool_weighted_multi_gpu_4",
    "attribution_ratio": 0.0664,
    "carbon_g_co2eq": 0.0259579,
    "grid_carbon_intensity_gco2perkwhr": 302.0,
    "grid_id": "US-NW-PSCO",
    "carbon_source": "agent_cache"
  },
  "cost": {
    "request_cost_usd": 0.00043,
    "cache_savings_usd": 0.0,
    "allowance_remaining_usd": 0.329591
  }
}
```

### Quick Notes on NeuralWatt's Energy Measurement

!!! info "Summary of their [docs]; and our own notes."

- We only have GPU numbers.
    - CPU, RAM, and other components are not included.
    - But we'll include some numbers based on publicly available data in future section.

- Shared server: NW measures whole server power use over the request's time.
    - Our energy 'share' is `our tokens / total tokens` during that time.

- Multi-GPU: All GPUs are accounted for.

- There is some variation between results.
    - The more idle the server, the more 'share' your request has.

### Cloud Results

!!! info "GPU energy as reported by NeuralWatt"

    Average of 5 runs; full range provided.

    Servers are shared, so the exact numbers depend on who else is running.
    So I provide an average.

| Model                 | Context | Prefill (cold) | Warm Request | Range        | Cache Hit |
| --------------------- | ------- | -------------- | ------------ | ------------ | --------- |
| [DeepSeek V4.1 Flash] | 16K     | 0.008 Wh       | 0.039 Wh     | 0.03-0.27 Wh | 97%       |
| [DeepSeek V4.1 Flash] | 128K    | 0.25 Wh        | 0.30 Wh      | 0.16-0.83 Wh | 98%       |
| [GLM-5.3 Flash]       | 16K     | 0.036 Wh       | 0.34 Wh      | 0.14-0.55 Wh | 71%       |
| [GLM-5.3 Flash]       | 128K    | 0.33 Wh        | 2.46 Wh      | 1.49-3.51 Wh | 96%       |
| [Kimi K3.1 Pro]       | 16K     | 0.052 Wh       | 0.14 Wh      | 0.10-0.46 Wh | 0%        |
| [Kimi K3.1 Pro]       | 128K    | 1.63 Wh        | 1.53 Wh      | 1.23-4.43 Wh | 91%       |
| [Qwen4 35B]           | 16K     | 0.047 Wh       | 0.26 Wh      | 0.25-0.27 Wh | 93%       |
| [Qwen4 35B]           | 128K    | 0.40 Wh        | 0.43 Wh      | 0.37-0.46 Wh | 97%       |

That Qwen4 is the very same one we tested! But, full sized, no quants!<br/>
(Ours is a little cut down)

!!! warning "Qwen4 35B is in opt-in `beta` on NeuralWatt"

    I have a *reeeeeal* hunch it's not running fully optimised yet.<br/>  
    Local shouldn't be faster on much weaker hardware; *especially when cloud GPU is not shared*.

## Cloud vs Local

For inference only.

See [Local vs Cloud Inference](#local-vs-cloud-inference) below for the impact on
the global power grid.

### GPU Only

!!! info "Direct comparison with local inference. Since we got GPU figures for both."

#### Same Model

| Setup | Model           | 16K     | 128K    |
| ----- | --------------- | ------- | ------- |
| Local | Qwen4 UD-Q4_K_M | 0.62 Wh | 0.96 Wh |
| Local | Qwen4 UD-IQ2_XS | 0.44 Wh | 0.74 Wh |
| Local | Qwen4 NVFP4     | 0.19 Wh | 0.21 Wh |
| Cloud | [Qwen4 35B]     | 0.26 Wh | 0.43 Wh |

#### Other Models

| Setup | Model                 | 16K        | 128K      |
| ----- | --------------------- | ---------- | --------- |
| Local | Ornith 1.5 9B         | 0.99 Wh    | 1.72 Wh   |
| Cloud | [DeepSeek V4.1 Flash] | 0.039 Wh ❗ | 0.30 Wh ❗ |
| Cloud | [GLM-5.3 Flash]       | 0.34 Wh    | 2.46 Wh ⚠️ |
| Cloud | [Kimi K3.1 Pro]       | 0.14 Wh    | 1.53 Wh   |

⚠️ Unexpectedly large. Anomaly? Happened over several days.  
❗ Very impressive.

### How Much Does Optimisation Matter?

!!! note "A lot more than you think."

    - This is why simply saying '*use local inference*' is not the full answer.
    - And why a model as small as `GLM-5.3 Flash` is using so much energy.

When I used `Qwen4 UD-*`, I followed the most popular setup guide ([Unsloth - Qwen4]);
which ran the most famous LLM inference engine (llama.cpp). The default that a 
new user would start with.

And even did a little bit of extra tuning ontop of that.

The result however, was worse than cloud inference; in terms of 
[impact on global power grid](#the-impact-on-global-power-grid).

On the other hand, using Basalt; which was specifically optimised for the same
GPU generation I have (Blackwell) ended up with a better result.

Misc notes:

- Decode is typically limited by ***memory bandwidth***, not compute.
- Qwen4 doesn't fit in my 16 GB of VRAM.
    - Meaning that we're swapping experts in and out of VRAM.
    - Some may be ran on CPU (in Basalt)

### How 'Shared' are the Cloud GPUs?

!!! note "The `attribution_ratio` tells us our share of the server's input and output tokens"

    So, `1 / share` is (very) *roughly* how many requests like ours ran at once.

    - But is not accurate, because prefill and decode are massively different in speed.
    - So this is more-so for curiosity; nothing else.

| Model                 | Context | Our share | Range of 5 runs | Requests like ours |
| --------------------- | ------- | --------- | --------------- | ------------------ |
| [Qwen4 35B]           | 16K     | 100%      | 100%            | 1                  |
| [Qwen4 35B]           | 128K    | 100%      | 100%            | 1                  |
| [DeepSeek V4.1 Flash] | 16K     | 3.0%      | 2.0%-7.6%       | 13-50              |
| [DeepSeek V4.1 Flash] | 128K    | 21%       | 12%-24%         | 4-8                |
| [Kimi K3.1 Pro]       | 16K     | 5.5%      | 2.8%-16%        | 6-36               |
| [Kimi K3.1 Pro]       | 128K    | 27%       | 18%-64%         | 2-5                |

Honestly, we need some more data here, more requests...

## The Impact on Global Power Grid

!!! info "But this isn't the full picture"

    NeuralWatt only gives us GPU numbers.  
    The rest of the server (CPU, RAM, fans, PSU losses) and cooling aren't included.

    ***And we still have to account for my mostly idle PC at home!***

### What's Missing in GPU Comparison Above?

- Rest of the server: 30%-50% of total wall power. ([HGX B300])
- Cooling, power delivery efficiency etc. (PUE)
    - 1.09 at [Google].
    - 1.54 [industry average].
    - 1.0 at home in *ideal* conditions
    - ~1.3 at home during summer with AC/cooling

!!! info "Full = (GPU + rest of server) * PUE + my idle PC"

### Local vs Cloud Inference

| Setup                  | Model                 | 16K          | 128K         |
| ---------------------- | --------------------- | ------------ | ------------ |
| Local, wall            | Qwen4 UD-Q4_K_M       | 1.33 Wh      | 2.03 Wh      |
| Local, wall            | Qwen4 UD-IQ2_XS       | 0.86 Wh      | 1.42 Wh      |
| Local, wall            | Qwen4 NVFP4           | 0.42 Wh      | 0.45 Wh      |
| Local, wall            | Ornith 1.5 9B         | 1.50 Wh      | 2.51 Wh      |
| Idle PC + cloud (full) | [Qwen4 35B]           | 0.98-1.74 Wh | 1.20-2.06 Wh |
| Idle PC + cloud (full) | [DeepSeek V4.1 Flash] | 0.20-0.24 Wh | 0.56-0.84 Wh |
| Idle PC + cloud (full) | [Kimi K3.1 Pro]       | 0.40-0.53 Wh | 2.31-3.76 Wh |

#### The Math

`Full == cloud + local`  
`cloud == GPU * server overhead * PUE` (`GPU` == GPU energy per request)  
`local == 120W * t` (120W == my idle PC, `t` == request time)

| Cloud       | Low                 | High               |
| ----------- | ------------------- | ------------------ |
| Busy models | `GPU * 1.25 * 1.09` | `GPU * 1.5 * 1.54` |

- 1.25-1.5: guess for rest of server on a busy box.  
- 1.09-1.54: PUE. ([Google], [industry average])

Kimi 128K, low:  
Idle PC: `120 * 6.9 / 3600`  
  = 0.23 Wh.  

Total: `(1.53 * (1.25 * 1.09)) + 0.23`  
  = 2.08 + 0.23  
  = 2.31 Wh.  

(As shown in table above)

### LLM Assisted Coding (Cloud) vs Gaming

!!! question "How much power is used when doing LLM-assisted programming?"

During *responsible* LLM assisted programming, the majority of the time is spent
by the person, reviewing, planning, making decisions. That is to say, ***most of
the time, large language models are not running***.

So we can calculate a rough estimate of 'real' power draw as  
`Avg wall power = Idle + (active% * (power above idle during generation))`

!!! note "During coding, we assume PC is mostly idle, user is in code editor."

| Activity              | 10% active | 25% active | 100% active |
| --------------------- | ---------- | ---------- | ----------- |
| [DeepSeek V4.1 Flash] | 152-175 W  | 201-257 W  | 443-668 W   |
| [Kimi K3.1 Pro]       | 229-304 W  | 392-581 W  | 1207-1962 W |

For reference, here is wall power draw for various games on my PC.

| Activity                    | 100% active | Relative to Max |
| --------------------------- | ----------- | --------------- |
| PC Idle                     | 120 W       | 22.2%           |
| Trails 3rd                  | 189 W       | 35.0%           |
| [BTD6 (Idle)]               | 205 W       | 38.0%           |
| BTD6                        | 265 W       | 49.1%           |
| Trails 2nd Chapter (Remake) | 456 W       | 84.4%           |
| Orcs Must Die 3             | 480 W       | 88.9%           |
| PEAK                        | 520 W       | 96.3%           |
| Cyberpunk 2077              | 540 W       | 100.0%          |
| Xbox Series X (Typical)     | 154 W       | 28.5%           |
| Xbox Series X (High Load)   | 220 W       | 40.7%           |

When I do LLM assisted, my % time active is 8-25% typically; depending on project.  
(Unless project has NoAI clause- then it's 0%).

#### Power Draw of 'Vibecoding'

!!! info "'Vibecoding' is the activity of 100% relying on Large Language Models for everything."

    While you sit back, and direct everything.

This can be quite power consuming.

When a typical person buys a Claude subscription; and uses the default of
`Opus 5.5`; they're effectively using ~800-1300W of power on average*.<br/>

!!! note "* Assuming model is in 1-2T parameter range; which is the common estimate."

Or, in simpler terms, 1.4-2.3x [RTX 5090s] at full power.

[Take this famous streamer](https://www.youtube.com/watch?v=sfAN5zGrC2w); for example;
whom launched 20+ subagents on several occasions.

<figure markdown="span">
  ![Swarm of subagents](./assets/xqc-agent-swarm.avif)
  <figcaption>xQc launches a swarm of 50 mixed Opus + Fable agents.</figcaption>
</figure>

I estimate that at ~65 kW of power, equal to any one of:

- 120 copies of my PC running Cyberpunk 2077.
- 113 maxed-out [RTX 5090s].
- 53 [average US homes].
- 295 Xbox Series X consoles under high load.
- 43 [space heaters] running at 1,500 W each.
- 9 [electric cars] driving at the [average US commute speed] of ~27 mph.

At that exact same moment.

### Energy Use of Everyday Activities

!!! info "Everything in life is always relative, so here's a few everyday things."

| Activity                               | Time      | Energy                                 |
| -------------------------------------- | --------- | -------------------------------------- |
| [Holiday flights: Gatwick <-> Menorca] | [~5 h]    | [~740 kWh in jet fuel] per passenger   |
| [Drive to work and back; ~27 mi]       | ~54 min   | [~7.6 kWh EV]; [~30 kWh] in [gasoline] |
| [Air conditioning; central 3-ton]      | 1 h       | ~2.7 kWh                               |
| [Load of laundry; electric dryer]      | [~72 min] | ~2.2 kWh                               |
| [Shower; electric heater]              | 8 min     | [~2.2 kWh]                             |
| [Load of dishwasher]                   | [~2 h]    | ~1.1 kWh                               |
| **[xQc's 50-agent swarm]**             | **1 min** | **~1.1 kWh**                           |
| [Fridge]                               | 24 h      | ~1.0 kWh                               |
| [Flat-screen TV]                       | 3 h       | ~0.36 kWh                              |
| [Boil a kettle]                        | [~6 min]  | ~0.11 kWh                              |
| [Microwave]                            | 3 min     | ~0.05 kWh                              |
| [Charge a Galaxy S24 Ultra; 0–100%]    | 1 h 27 m  | ~0.026 kWh                             |

### My Own LLM Usage (Work + Personal)

!!! info "For extra reference"

My usage was ~15.5kWh between Dec 1-14, 2026.  
This is roughly equal to any one of:

| 2026                      | Time/Amount |
| ------------------------- | ----------: |
| Cyberpunk 2077            |        37 h |
| EV work trips             |        ~2.0 |
| Gasoline work trips       |       ~0.52 |
| 15–20 minute showers      |        ~3-4 |
| Flat-screen TV            |      ~129 h |
| [Central AC]              |        ~6 h |
| [Beef patties] (in [CO₂]) |        ~1.7 |
| xQc's 50 agent swarm      |   ~14.3 min |

btw, I don't drive. I work from home.  
Or do holidays.

## The Other End of the Spectrum

!!! info "Not everyone uses LLMs in what I'd consider a 'reasonable' manner."

### Example A

!!! info "For some people, this tech is just a means to an end."

And that end is money.

<figure markdown="block">

=== "Concurrency by Model"
    ![Concurrent requests by model, peaking at ~1,950][by-model]

=== "Token Usage"
    ![~1.55 billion tokens at peak, ~1 billion cached][token-usage]

  <figcaption>Recreated from screenshot shared on Discord. (Privacy Reasons)<br/>
  ~570 concurrent requests on average, ~1,950 at peak.</figcaption>
</figure>

That's *one person*.

What for? Generating reports for investors.  
More tokens in, more profit out; they say.

Nothing more to be said.

### Example B

!!! info "Some folks out there run what they call '[Software Factories]'."

Basically, automating the process of writing software itself.

Take [Rune] from [Anomaly] (OpenCode) for an open-source example.  

They'd rather you [open an issue than submit a pull request].  
They say their agents usually make short work of it.

<figure markdown="span">
  [![Rune issue #3067]][this issue]
  <figcaption>Issue #3067 · 10:44 UTC · Agent Submitted Issue</figcaption>
</figure>

<figure markdown="span">
  [![Rune PR #3072]][PR]
  <figcaption>PR #3072 · ~25 min later · Auto Fixed & Merged by Agent</figcaption>
</figure>

[A recent viral tweet] on the topic mentioned using **22 Claude Ultra accounts**.

I'd struggle to use up 1/50th of that...  
Oh golly...

!!! note "[It'd take ~52 of me to match the average Anomaly employee.][52x]"

## On the Environmental Impact of Excessive Usage

!!! note "While this is mainly an apolitical post, it is quite hard to ignore."

    So I'll keep it brief.

As you can imagine, there is unprecedented demand for this tech.
Unfortunately, this demand leads to increased global energy consumption.

That demand leads to the rapid buildout of datacenters. Often near less developed
areas where land is cheap. Today, local residents of lower-income communities are
often met with much increased cost of energy to meet the new demand as basically
all of it is drawn from the local grids.

!!! note "[Although- some efforts are being made] to address this. I don't believe for them to be sufficient."

[Sometimes trees have to be cut], which impacts the local wildlife. Likewise,
when the electricity demand is greater; CO2 emissions rise as not all demand
is met with clean energy.

So who's using all those tokens?

Over 4 weeks on [Cursor]:

- Top 1% of users: **22.8%** of all tokens.
- Top 10%: **63.6%**.
- Bottom 50%: **2.3%**.

Businesses are much the same, [OpenAI] found that the top 10% of firms generated
**8.1x** as many *output* tokens per active user as a typical firm. Various
different sources all point to the same asymmetry.

This very much draws analogues to the *concentration of wealth* in society and
the general discourse around it in social spaces. Very little pressure is put
on those at the top; while everyday, folks on social media are ripping on
those that only use <3% of the share.

!!! note "You may have noticed that I haven't mentioned *water* anywhere."

    In my research, I found the impact of water usage to be negligible.  

    Conventionally, the main concern is that:  

    - Datacenters could discharge their waste heat into local water sources.
    - The heat would raise the temperature of the water. 
    - Harming the aquatic ecosystems around it. (Oxygen levels)

    In practice, evidence points towards this *not* being the case.
    
    Datacenters that use water only typically discharge a small amount of it-
    to wastewater utilities, not back to wildlife. This is due to longstanding
    regulations aiming to prevent chemical contamination.
    (Think of the old manufacturing plants)

    What *is* true is that DCs which rely on evaporation for cooling can consume
    a considerable amount of freshwater. This can be a problem by making water
    scarcity in drought-prone regions worse.

## Summary

- Most energy is in generating output, not reading input.
- Local inference is ***heavily*** dependent on good software optimisation.
    - You *really* want something hardware-specialised, like [Basalt] or [Strata].
    - Performance is mostly limited by memory (VRAM) bandwidth; not compute.
    - Without optimised inference engine, results are often *worse* than cloud inference in terms of global power draw.
- Typical LLM *assisted* programming uses less electricity than gaming.
- While vibecoding, *especially* with agent swarms is quite power-hungry.

<style>
  [role="tooltip"] > .md-tooltip2__inner { white-space: pre-line; }
</style>

[Power meter at the wall]: ../../images/power-meter-at-wall.avif
[BTD6 (Idle)]: ../../images/btd6-idle.webp
[Qwen4-35B-A3B]: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
[Ornith 1.5 9B]: https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF
[Basalt]: https://github.com/jesdga95/basalt
[Strata]: https://github.com/niko1221/strata
[llama.cpp]: https://github.com/ggml-org/llama.cpp
[jesdga/Qwen4-35B-A3B-Basalt]: https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt
[NeuralWatt]: https://neuralwatt.com/
[Energy Methodology]: https://docs.neuralwatt.com/energy-methodology
[docs]: https://docs.neuralwatt.com/energy-methodology
[DeepSeek V4.1 Flash]: https://portal.neuralwatt.com/models/deepseek-v4.1-flash
[GLM-5.3 Flash]: https://portal.neuralwatt.com/models/glm-5.3-flash
[Kimi K3.1 Pro]: https://portal.neuralwatt.com/models/kimi-k3.1-pro
[Qwen4 35B]: https://portal.neuralwatt.com/models/qwen4-35b
[HGX B300]: https://www.techinsights.com/ja/node/61964
[HGX B200 server]: https://www.servethehome.com/asrock-rack-8u8x-gnr2-syn-b200-review-nvidia-hgx-b200-8-gpu-server-intel-xeon/5/
[Vultr]: https://docs.vultr.com/inference-cookbook/cuda/getting-started/hardware-overview
[Google]: https://arxiv.org/abs/2508.15734
[industry average]: https://intelligence.uptimeinstitute.com/resource/uptime-institute-global-data-center-survey-2025
[Anomaly]: https://anoma.ly/
[Unsloth - Qwen4]: https://unsloth.ai/docs/models/qwen4
[RTX 5090s]: https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/ "“Total Graphics Power (W) 575”"
[average US homes]: https://www.eia.gov/tools/faqs/faq.php?id=97&t=3 "“an average of about 899 kWh per month.”"
[space heaters]: https://spes.vt.edu/content/dam/pubs_ext_vt_edu/2901/2901-9014/BSE-301.pdf#page=2 "“Heater (portable) = 750–1500”"
[electric cars]: https://www.fueleconomy.gov/feg/pdfs/guides/FEG2024.pdf#page=49 "• “Model Y RWD”&#10;• “kWh/100 mi”&#10;• “28/26/30”"
[average US commute speed]: https://www.fhwa.dot.gov/policyinformation/2022Summary_of_Travel_Trends_Report.pdf#page=58 "• “Privately owned vehicle”&#10;• “Average Commute Speed (Miles per Hour)”&#10;• “26.59”"
[Holiday flights: Gatwick <-> Menorca]: https://www.airportdistancecalculator.com/flight-lgw-to-mah.html "London Gatwick to Menorca: 1,301 km each way."
[~5 h]: https://www.momondo.co.uk/flights/gatwick-airport-lgw/mao-menorca "Direct flights take about 2 h 20 min to 2 h 30 min each way."
[~740 kWh in jet fuel]: https://www.gov.uk/government/publications/greenhouse-gas-reporting-conversion-factors-2026 "If you fly economy, your share of the jet fuel works out to about 370 kWh each way, based on the UK short-haul average."
[Drive to work and back; ~27 mi]: https://www.fhwa.dot.gov/policyinformation/2022Summary_of_Travel_Trends_Report.pdf#page=58 "• “Average Commute Trip Length (Miles)” “13.56”&#10;• “Average Commute Travel Time (Minutes)” “26.94”"
[~7.6 kWh EV]: https://www.fueleconomy.gov/feg/pdfs/guides/FEG2024.pdf#page=49 "• “Model Y RWD”&#10;• “kWh/100 mi”&#10;• “28/26/30”"
[~30 kWh]: https://www.fueleconomy.gov/feg/pdfs/guides/FEG2024.pdf#page=29 "• “MPG”&#10;• “RAV4 A-S8, 2.5L, 4cyl 30 27/35”"
[gasoline]: https://www.epa.gov/greenvehicles/fuel-economy-and-ev-range-testing "“A gallon of gasoline has the energy equivalent of 33.7 kilowatt-hours of electricity.”"
[Load of laundry; electric dryer]: https://www.energystar.gov/products/clothes_dryers/key_product_criteria "• “Combined Energy Factor (lbs/kWh)” “3.93”&#10;• “8.45 lbs for standard dryers”"
[~72 min]: https://www.energystar.gov/productfinder/product/certified-clothes-dryers/details/2265533/export/pdf "“Estimated Energy Test Cycle Time (min): 72”"
[Shower; electric heater]: https://www.epa.gov/watersense/data-and-information-used-watersense#Savings%20from%20Avoided%20Water%20Heating "• “Average % of Shower Water that is Hot” “67.3”&#10;• “0.16421 kWh/gallon”"
[~2.2 kWh]: https://www.epa.gov/watersense/showerheads#Shower%20With%20Power "“standard showerheads use 2.5 gallons of water per minute”"
[Load of dishwasher]: https://www.energystar.gov/products/dishwashers/key_product_criteria "• “≤ 240 kWh/year”&#10;• “215 cycles per year”"
[~2 h]: https://products.geappliances.com/appliance/gea-support-search-content?contentId=18914 "“up to two hours or more under certain conditions.”"
[xQc's 50-agent swarm]: #power-draw-of-vibecoding "“At 1,300 W per agent, 50 active agents would draw ~65 kW”"
[Air conditioning; central 3-ton]: https://basc.pnnl.gov/resource-guides/air-conditioning "• “One ton equals 12,000 Btu/hour of cooling capacity.”&#10;• “36 = 3 Ton (36,000 Btu/hr)”&#10;• “SEER2 rating of 13.4 or higher”&#10;~2.7 kW = 36,000 ÷ 13.4"
[Central AC]: https://basc.pnnl.gov/resource-guides/air-conditioning "• “One ton equals 12,000 Btu/hour of cooling capacity.”&#10;• “36 = 3 Ton (36,000 Btu/hr)”&#10;• “SEER2 rating of 13.4 or higher”&#10;~2.7 kW = 36,000 ÷ 13.4"
[Fridge]: https://www.energy.gov/femp/purchasing-energy-efficient-residential-refrigerators "“Annual Energy Use (kWh)”&#10;“363.5”"
[Flat-screen TV]: https://spes.vt.edu/content/dam/pubs_ext_vt_edu/2901/2901-9014/BSE-301.pdf#page=2 "“Flat screen = 120”"
[Boil a kettle]: https://www.carbonfootprint.com/energyconsumption.html "“0.11 kWh per use (heating 1 Litre)”"
[~6 min]: https://www.sust-it.net/kettles-energy-efficient/ "“Time to boil: 6 min 7 secs approx.”"
[Microwave]: https://spes.vt.edu/content/dam/pubs_ext_vt_edu/2901/2901-9014/BSE-301.pdf#page=2 "“Microwave oven = 750–1100”"
[Charge a Galaxy S24 Ultra; 0–100%]: https://www.dxomark.com/samsung-galaxy-s24-ultra-battery-test/#charging-fullCharge "“The recommended 45W charger needed 1 hour and 27 minutes to fully charge the battery.”&#10;~26 Wh from the wired charging curve."
[CO₂]: https://www.epa.gov/energy/greenhouse-gas-equivalencies-calculator-calculations-and-references#:~:text=Electricity%20used%20(kilowatt-hours) "“3.94 × 10⁻⁴ metric tons CO₂/kWh”"
[Beef patties]: https://css.umich.edu/sites/default/files/publication/CSS18-10.pdf#page=28 "• “quarter pound U.S. beef”&#10;• “GHGE kg CO2 eq.” “3.7”"
[by-model]: ./assets/concurrency-model.svg
[token-usage]: ./assets/token-usage.svg
[Software Factories]: https://x.com/zachlloydtweets/article/2077056692987027758?lang=en
[Rune]: https://github.com/anomalyco/rune#contributing
[open an issue than submit a pull request]: https://github.com/anomalyco/rune/blob/f7b14de30fed23e6ff6e2e5c94d71c1af9a7c65e/README.md#contributing
[this issue]: https://github.com/anomalyco/rune/issues/3067
[PR]: https://github.com/anomalyco/rune/pull/3072
[Rune issue #3067]: ./assets/rune-issue.avif
[Rune PR #3072]: ./assets/rune-pr.avif
[A recent viral tweet]: https://x.com/Steve_Yegge/status/2127977854944288923
[52x]: https://x.com/TheSewer56/status/2132566715179385294?s=20
[Cursor]: https://cursor.com/insights/the-asymmetry-of-token-consumption "The asymmetry of token consumption, 1 September 2026. See the first chart."
[OpenAI]: https://openai.com/index/enterprise-ai-in-2027/ "ChatGPT Enterprise customers (per footnote 1); Teams/Business not mentioned."
[Sometimes trees have to be cut]: https://www.theguardian.com/environment/ng-interactive/2026/oct/22/finland-google-felling-trees-datacentre "Google illegally cutting a ~(1800m x 1800m) area of forest. Which it wouldn't replant all of."
[Although- some efforts are being made]: https://www.iea.org/reports/key-questions-on-energy-and-ai ""we project that onsite projects could cover 6-13% of total growth in data centre capacity to 2030""
