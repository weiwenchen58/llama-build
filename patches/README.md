# Native parser tool grammars

The extension reuses llama.cpp's native Jinja rendering, selected handler,
PEG parser, format metadata and output mapper. The request carries ordinary
JSON Schema tools and optional sampling constraints. The engine rejects
`native_tool_format` because the parser owns each model's format.

Pinned sources:

- llama.cpp `b12977` (`1579b02545274244eb159d204218d8dfab37baf0`)
- LLGuidance `d795912fedc7d393de740177ea9ea761e7905774`

Apply both patches. CMake applies the Rust patch to the actual Cargo source.
CPU tests run before the Windows CUDA package build. Compilation, no-model
validation, real-model inference and AIOS integration are separate results.
Windows first links the shared CPU `llama-common` target before compiling CUDA,
so missing DLL exports fail early. Referenced grammar/Unicode helpers are exported;
the LLGuidance target carries its Windows system-library dependencies.

## Tool parameter constraints

Check `GET /props` for `tool_parameter_constraints.version == 1` before relying
on this extension. An older server may ignore unknown request fields. Use the
same body for `POST /apply-template` and `POST /v1/chat/completions`.

```json
{
  "messages": [{"role": "user", "content": "Prepare a preview."}],
  "tools": [{
    "type": "function",
    "function": {
      "name": "preview",
      "parameters": {
        "type": "object",
        "properties": {
          "variant_id": {"type": "string", "minLength": 1},
          "width": {"type": "integer"},
          "scale": {"type": "number"},
          "cache_only": {"type": "boolean"}
        },
        "required": ["variant_id", "width", "scale"],
        "additionalProperties": false
      }
    }
  }],
  "tool_choice": "required",
  "tool_parameter_constraints": {
    "preview": {
      "variant_id": {"enum": ["v001", "v002"]},
      "width": {"enum": [512, 768, 1024]},
      "scale": {"minimum": 0.25, "maximum": 1.5, "multipleOf": 0.25},
      "cache_only": {"const": true}
    }
  }
}
```

The map is keyed by function name, then parameter name. Omit the field to
disable it. Each request starts with the declared schema. The grammar compiler
intersects a private copy with the supplied constraints after template rendering.
Tools, descriptions and message history remain visible as supplied. Keep hidden
candidates out of those fields. A valid ID can still identify the wrong model.
Validate the completed call against current application state before executing it.

| Declared type | Sampling constraints |
| --- | --- |
| Scalar | `enum` (nonempty), `const`, `allOf`, `anyOf`, `oneOf` when LLGuidance proves disjointness |
| String | `pattern`, `minLength`, `maxLength`, `format` |
| Integer and number | `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, positive `multipleOf` |
| Homogeneous array | `items`, `minItems`, `maxItems` (explicit dynamic bounds up to 1024 after intersection) |
| Object | `properties` on existing fields, recursively |

Use explicit single types and JSON values of the declared type. Send integer
choices as JSON integers. The pinned compiler represents numbers as doubles.
Dynamic numeric values are limited to an absolute value of 9007199254740991.
Use strings for larger identifiers or values requiring exact decimal spelling.
Signed values are tested for divisibility by magnitude. Decimal bounds admit
shorter fractions such as `0.3` in `[0.25, 0.35]` with `multipleOf: 0.1`.
Optional arguments remain optional. The map cannot introduce a new parameter,
change its type, or change which fields are required.

The [pinned LLGuidance schema compiler](https://github.com/guidance-ai/llguidance/blob/d795912fedc7d393de740177ea9ea761e7905774/docs/json_schema.md)
supports more numeric constraints than the [b12977 GBNF converter](https://github.com/ggml-org/llama.cpp/blob/b12977/grammars/README.md).
Patterns use search semantics. Anchor a whole ID with `^v[0-9]{3}$`. Lookaround
is unsupported. Formats include date-time, date, time, duration, email, hostname,
ipv4, ipv6 and uuid. Format matching checks syntax. Unsupported keywords,
conflicting constraints and missing native bindings fail the request.

Use `auto`, `required`, a named function or an allowed subset. `none` disables
tool sampling. Other tools may use Lark. The same tool cannot use both features.
The prompt remains unchanged when switching candidate sets. The tagged object
still controls required fields, order and uniqueness. Each value is compiled
separately with access to its tool's local `$defs`. Unconstrained free text
with only static length limits stops at the first complete closing marker,
including overlap checks. Reserved opening prefixes apply only at the start.
Dynamic text constraints, explicit candidate languages and Lark bodies require
a lossless encoding. An encoding error identifies the tool, parameter and
closing marker. A successful alternate text encoding clears that error.
A non-text alternative cannot compensate for a missing text encoding.

MiniCPM5 accepts raw text up to `</param>` and CDATA up to the literal
`]]></param>`. The two closing parts must be adjacent. An isolated `]]>`
or `</param>` can occur inside CDATA. The full closing marker still cannot
occur there. This is the model's wire format, not a general XML codec.
A leading `<![CDATA[` selects the wrapped form. An opener later in raw
text is ordinary content. In a string/null union, bare `null` is JSON null
and `<![CDATA[null]]>` is the string `"null"`. In mixed parameters the bare
object, array, number and boolean prefixes are reserved for the corresponding
declared JSON types, so the free-text lexer cannot bypass those schemas.
Use CDATA for conflicting text where available. A template without a second
string encoding cannot reliably distinguish all such values.

Gemma 4 uses the same codec for either extension. Fixed keys follow the
template's stable case-insensitive ordering. Bare schema keys that could
be reinterpreted as quoted keys are rejected. A nested constraint applies
only to its targeted leaf. A free-text value consumes its own closing token.

The LLGuidance matcher can stop at the last permitted token or after EOS.
Once it has stopped in an accepting state, its mask permits only EOS. The
sampler treats that EOS as a no-op, including the extra EOS sampled after
an accepted final speculative draft. Invalid tokens and matcher errors still
fail the request. The native regression uses the bundled Qwen vocabulary.

## Lark input grammar

Native requests containing a Lark tool body use a finite budget of 2,000,000
Earley items per mask step. Open text in patch lines can span many token paths.
Requests with parameter constraints alone keep the upstream 50,000-item
budget. Native sampling uses contiguous literal lexemes and a single bounded
whitespace lexeme. In auto mode a repeated JSON tool section is optional as
a whole. Each iteration must contain a call.

A grammar tool has exactly one required string property `input` with
`additionalProperties: false`. Its `function.input_grammar` is an object with
`syntax: "lark"` and a nonempty `definition`, for example:

```json
{"syntax":"lark","definition":"start: expr\nexpr: /[0-9]+/ | \"(\" expr \"+\" expr \")\""}
```

Ordinary tools retain `parameters` JSON Schema. Responses and streaming deltas
use native `tool_calls`. Tool choice may be auto, required, none, or a named
function. There is one continuous generation, no second completion, output
repair or retry without constraints.

`/props.native_tool_input_grammar` reports version 3, syntax `lark`, and
`native_parser: true`. This is an engine capability, not a promise that every
upstream handler or arbitrary schema has a supported codec. Missing semantic
bindings, unsupported constraints, invalid grammar and lossy encodings fail.
Requests without an enabled grammar tool retain the upstream path.

## Native format as the source

The sampling graph is derived from native PEG nodes. Tool/argument semantics
identify the bindings. Context-specific graph copies keep shared string rules
from mixing grammars between tools. AC and explicit grammar overrides are
handled during composition; output retains the original parser and mapper.
Native prefix-control metadata retains thinking, content, fallback and call-entry
states. Prefill is consumed by the same DFA; native GBNF continuations are derived
after the exact call-entry marker. Nested triggers cannot skip their outer section.
Native literal nodes
supply the control tokens needed by the tokenizer.

Gemma's original parser registers generic value-codec metadata referring to its
existing string, object, array, key and delimiter nodes. There is no second
model-specific table of wire strings. Generic tagged arguments receive
transparent semantic metadata at their existing construction point.

Formats understood by the upstream automatic parser can be added as Jinja
files and test cases. The same executable reads these data at runtime; no new
C++ format registration is needed. `formats/` now contains test fixtures only,
including a synthetic new template, rather than request-format descriptors.
No model-format JSON is required in AIOS. Function parameter roots are objects;
empty parameters use the existing upstream normalization. Native tagged keys that
the original mapper would trim are rejected, rather than silently renamed. A new encoding primitive outside the
supported semantic/codec operations requires an explicit capability extension.

## Supported constraints and limits

- JSON arguments use the pinned LLGuidance JSON Schema compiler. Lark body
  recursion is retained and encoded as JSON string content when needed.
- Tagged objects use explicit properties and required fields. Unsupported
  object-level constraints or value codecs fail instead of being dropped.
- Native value codecs support strings, fixed objects, typed dictionaries,
  homogeneous arrays, local definitions and supported unions. Gemma rejects
  a mixture of fixed and schema-valued extra keys in the same dictionary.
- Strict raw/CDATA encodings must represent the entire submitted language. Each
  retained encoding is checked for complete delimiter and overlap collisions,
  including recursion and ignored text. Reserved native prefixes are checked.
  An unsafe alternative is removed only if another can represent the whole
  language; otherwise the request fails.
- A language whose strings require different encodings, with no single encoding
  covering the whole language, may be conservatively refused. This is not a
  general inverse-codec implementation.
- Native formats cannot encode arbitrary strings losslessly. Full arbitrary-source
  apply_patch may conflict with raw/CDATA delimiters. Do not narrow its grammar
  or claim full support from an encodable sample.
- Tool-body special tokens, nested grammars, generation attributes and parametric
  rules are unsupported. Custom top-level grammar, response schema, pure-content
  override and continuation editing cannot be combined with this extension.
- Clients must wait for a successful final tool-call response. Partial,
  truncated, failed or cancelled output is not an executable call.

## Verification

The existing test runner uses real LLGuidance masks with byte and compound
synthetic tokens. It checks mixed ordinary/nested schemas, independent body
languages, repeated calls, decoded arguments, streaming prefixes, invalid output,
raw delimiter proof and native thinking/prefill. The full Codex patch grammar
is exercised with sibling tools on Qwen3-Coder and Qwen3.5. It must still fail on
MiniCPM5 and Gemma 4 because that language can contain their delimiters. Existing PEG, chat-PEG,
auto-parser and JSON-schema suites also run without a model.

Freeze the test binary, add a new Jinja template and a case in `formats/tests.json`,
then rerun it to verify data-only extension. Keep the binary hash, template and
observed output. Real tokenizer/GPU, performance and AIOS acceptance must be
recorded separately.
