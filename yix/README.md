# Yix Language Spec (Draft)

Yix is a small, deterministic, pure language whose AST is expressed directly in YAML. Programs evaluate to JSON values and are designed to be cacheable and fully reproducible.

## Goals

- **Deterministic evaluation**: identical inputs produce identical outputs.
- **Cacheable results**: evaluation can be memoized by AST + inputs.
- **Pure semantics**: no side effects or external state.
- **YAML-native AST**: the program structure is expressed as YAML nodes, not embedded code strings.

## Non-Goals / Explicit Restrictions

Yix programs **cannot** access:

- The filesystem
- The network
- Environment variables
- Time or randomness
- Any other external state

## Values

Yix evaluates to JSON values:

- `null`
- `boolean`
- `number`
- `string`
- `array`
- `object`

Functions exist only during evaluation and are not JSON-serializable outputs.

## Evaluation Model

- **Call-by-value (strict)**
- **Pure**: no observable effects
- **Deterministic**: no hidden state
- **No iteration constructs**: recursion is used for repetition

## AST Shape

Every expression is a YAML mapping with **exactly one** top-level key indicating the node type. All node payloads must follow the shapes below.

### Literal

```yaml
lit:
  json: { "hello": "world", "ok": true }
```

### Reference

```yaml
ref: "x"
```

### Function (lambda)

```yaml
fn:
  params: ["x", "y"]
  body:
    ref: "x"
```

### Call

```yaml
call:
  fn:
    ref: "f"
  args:
    - lit:
        json: 1
    - lit:
        json: 2
```

### Let (non-recursive)

```yaml
let:
  bindings:
    x:
      lit:
        json: 1
    y:
      lit:
        json: 2
  body:
    ref: "x"
```

### Letrec (recursive)

Bindings in `letrec` may reference each other, including self-reference for recursion. Implementations should allow recursive references to functions.

```yaml
letrec:
  bindings:
    fact:
      fn:
        params: ["n"]
        body:
          if:
            cond:
              call:
                fn: { ref: "eq" }
                args:
                  - { ref: "n" }
                  - { lit: { json: 0 } }
            then: { lit: { json: 1 } }
            else:
              call:
                fn: { ref: "mul" }
                args:
                  - { ref: "n" }
                  -
                    call:
                      fn: { ref: "fact" }
                      args:
                        -
                          call:
                            fn: { ref: "sub" }
                            args:
                              - { ref: "n" }
                              - { lit: { json: 1 } }
  body:
    call:
      fn: { ref: "fact" }
      args: [{ lit: { json: 5 } }]
```

### If

```yaml
if:
  cond:
    ref: "ok"
  then:
    lit:
      json: "yes"
  else:
    lit:
      json: "no"
```

### Host Function Call

Host functions are pure, deterministic primitives provided by the host environment.

```yaml
host:
  name: "sha256"
  args:
    - lit:
        json: "hello"
```

## Name Resolution

- `ref` resolves identifiers in the current lexical environment.
- `let` introduces non-recursive bindings.
- `letrec` introduces recursive bindings, primarily for self-referential functions.

## Errors (Minimal)

Evaluation may fail with errors such as:

- Unknown variable
- Wrong arity
- Unknown host function
- Invalid AST shape

The error representation is implementation-defined for now.

## Determinism & Cacheability

- Evaluation is deterministic and side-effect-free.
- Results can be cached by hashing the normalized AST and any provided input values.
- Host functions must be pure and deterministic to preserve cacheability.

