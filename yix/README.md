# Yix Language Spec (Draft)

Yix is a small, deterministic, pure language whose AST is expressed directly in YAML. It evaluates to JSON values and disallows any effects (no I/O, no randomness, no environment access, no filesystem access).

## Goals

- **Deterministic evaluation**: same input yields the same output.
- **Cacheable results**: evaluation can be memoized by AST + inputs.
- **Pure semantics**: no side effects, no external state.
- **YAML-native AST**: the program structure is expressed as YAML nodes, not embedded code strings.

## Values

Yix evaluates to JSON values:

- `null`
- `boolean`
- `number`
- `string`
- `array`
- `object`

Functions are values only during evaluation and cannot be serialized as JSON outputs.

## Evaluation Model

- **Call-by-value (strict)**
- **Pure**: no observable effects
- **Deterministic**: no hidden state

## AST Nodes

Each expression is represented as a YAML mapping with exactly one top-level key indicating the node type.

### Literal

```yaml
lit:
  json: { "hello": "world", "ok": true }
```

### Variable

```yaml
var: "x"
```

### Function (lambda)

```yaml
fn:
  params: ["x", "y"]
  body:
    var: "x"
```

### Call

```yaml
call:
  fn:
    var: "f"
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
    var: "x"
```

### Letrec (recursive)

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
                fn: { var: "eq" }
                args:
                  - { var: "n" }
                  - { lit: { json: 0 } }
            then: { lit: { json: 1 } }
            else:
              call:
                fn: { var: "mul" }
                args:
                  - { var: "n" }
                  -
                    call:
                      fn: { var: "fact" }
                      args:
                        -
                          call:
                            fn: { var: "sub" }
                            args:
                              - { var: "n" }
                              - { lit: { json: 1 } }
  body:
    call:
      fn: { var: "fact" }
      args: [{ lit: { json: 5 } }]
```

### If

```yaml
if:
  cond:
    var: "ok"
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

- `var` nodes resolve identifiers in the current lexical environment.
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

