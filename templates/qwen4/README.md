# Qwen4 llama.cpp Chat Template (Experimental)

## Status

**Experimental compatibility candidate — not a verified default.**

This template is a starting point for the Qwen4-35B-A3B GGUF workflow in Unsloth Studio with llama.cpp. It has not yet been validated against the exact GGUF tokenizer metadata or executed end-to-end in the target Studio/llama.cpp build.

A Jinja syntax check does not prove model-protocol compatibility. The tokenizer's embedded chat template and the exact model release remain authoritative.

## File

- `unsloth-studio-llama.cpp-enhanced.jinja` — candidate chat template.

## Intended environment

- Model family: Qwen4 (verify exact model revision).
- Artifact: GGUF, including UD-IQ1_S variants.
- UI/runtime: Unsloth Studio using llama.cpp.
- Use: chat serialization and tool-call formatting, subject to runtime validation.

Quantization does not by itself determine the chat template. Use the template matching the exact model/tokenizer release.

## Important limitations

1. **Verify native protocol first.** Compare this file with the chat template embedded in the exact GGUF and the model publisher's official template. Do not replace native special tokens or tool-call structure based only on this candidate.
2. **Runtime validation is required.** Unsloth Studio's Jinja validation and llama.cpp's Jinja execution are separate compatibility layers.
3. **Multimodal placeholders are not payload handling.** Text placeholders do not implement media preprocessing, token IDs, crops, patches, timestamps, or payload transport. Those belong to the model processor/runtime.
4. **Tool calling must be tested.** Validate tool schema injection, assistant tool-call serialization, multiple calls, result association, and the next assistant turn in the actual runtime.
5. **Reasoning controls are runtime-dependent.** The template accepts listed variables, but only runtime-exposed variables affect rendering. It cannot guarantee a lower hidden reasoning-token budget.
6. **No independent prompt-injection boundary.** Preserve llama.cpp's trusted/untrusted input handling and tokenizer behavior. Text delimiters are not a substitute for runtime input marking.
7. **Generation masks are runtime-specific.** The `generation` block is a llama.cpp/compatible extension; validate it with the exact parser rather than plain Jinja2 alone.

## Installation

1. Back up the current model chat template or Studio configuration.
2. Open the model's **Chat template → Edit** control in Unsloth Studio.
3. Paste this candidate or select the file if the Studio build supports file import.
4. Save it as a separate model preset; do not overwrite the only known-good configuration.
5. Load the model and run the validation matrix.

## Validation matrix

| Scenario | Required observation |
|---|---|
| Plain text | User/assistant turns preserve order and content. |
| Thinking enabled | Model enters and exits its expected reasoning mode. |
| Thinking disabled | No unwanted reasoning prefix or historical reasoning is serialized. |
| Tool call | Runtime recognizes the expected tool-call structure. |
| Multiple tool calls | Calls and results remain correctly associated and ordered. |
| Long context | No unexpected truncation or template expansion. |
| Image/audio/video | Processor receives original media payloads in expected order. |
| Continuation prompt | Assistant generation starts with the correct prefix. |

Record the exact model filename, GGUF metadata, Studio version, llama.cpp build, template variables, test prompts, and observed output before promoting this template.

## Token-efficiency note

A chat template can avoid redundant serialization and control visible prompt structure. It does not rewrite the model's internal reasoning algorithm. Do not remove required markers, tool schemas, history, or multimodal metadata to chase a lower token count. Measure actual tokenization and compare output quality before accepting compression.

## Promotion criteria

Promote only after comparing with the exact GGUF's embedded/native template, passing the validation matrix in the target runtime, verifying required tool and multimodal behavior, comparing token counts and response quality, and recording tested runtime versions and limitations.
