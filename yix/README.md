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

## Program Shape

A Yix program is a YAML mapping with three keys:

- `imports`: a map of strings, where each value is a string describing an import.
- `exports`: a single expression.

The AST root for evaluation is whatever is placed in `exports`.

```yaml
imports:
  std: "builtin://std"
exports:
  ref: "answer"
```

## Values

Yix evaluates to JSON values:

- `null`
- `boolean`
- `number`
- `string`
- `array`
- `object`

Functions exist only during evaluation and are not JSON-serializable outputs.

## Identifiers

Identifiers may include symbols, not just alphanumeric characters.

## Evaluation Model

- **Call-by-value (strict)**
- **Pure**: no observable effects
- **Deterministic**: no hidden state
- **No iteration constructs**: recursion is used for repetition

## Expressions

Yix is expression-centric. Each expression is represented as a YAML mapping with **exactly one** top-level key indicating the node type, except for function applications which are represented as non-empty arrays of expressions.

### Literals

Literals use `lit:` and whatever value follows is taken as-is (no further parsing).

```yaml
lit: "hello world"
```

### List Literals

Lists are expressions so their elements can be expressions. Lists also support spread elements using `...:` to splice another list.

```yaml
list:
  - lit: 1
  - ref: "x"
  -
    - ref: "add"
    - lit: 2
    - lit: 3
  - ...:
      ref: "rest"
```

### Dict Literals

Dicts are expressions so their values can be expressions. Dicts are represented as a list of `{ k, v }` entries and can include spreads using `...:` to merge another dict.

```yaml
dict:
  - k:
      lit: "name"
    v:
      lit: "yix"
  - k:
      lit: "count"
    v:
      ref: "n"
  - k:
      lit: "total"
    v:
      - ref: "add"
      - ref: "a"
      - ref: "b"
  - ...:
      ref: "more"
```

### References

```yaml
ref: "x"
```

### Function Applications

Function application is a non-empty array of expressions. The first element is the function expression, and the remaining elements are argument expressions. Applications also support `...:` spreads to splice another list of arguments.

```yaml
- ref: "add"
- lit: 1
- lit: 2
- ...:
    ref: "restArgs"
```

### Lambdas

Lambdas may include a rest parameter using `...:` in the params list. The rest parameter must be the final param.

```yaml
fn:
  params:
    - "x"
    - ...: "rest"
  value:
    ref: "x"
```

### Do Expressions

A `do` expression evaluates a non-empty list of statements, followed by a final expression. The last element in the list must be an expression.

```yaml
do:
  - val:
      x:
        lit: 1
      y:
        lit: 2
  - fn:
      add:
        params:
          - "a"
          - "b"
        value:
          - ref: "plus"
          - ref: "a"
          - ref: "b"
  -
    - ref: "add"
    - ref: "x"
    - ref: "y"
```

#### `val` Statements

A `val` statement is a map of eager bindings. None of the bindings can see each other.

```yaml
val:
  x:
    lit: 1
  y:
    lit: 2
```

#### `fn` Statements

A `fn` statement is a map of function bindings. All bound functions can see each other (recursive scope).

```yaml
fn:
  even:
    params:
      - "n"
    value:
      - ref: "isZero"
      - ref: "n"
  odd:
    params:
      - "n"
    value:
      - ref: "even"
      -
        - ref: "dec"
        - ref: "n"
```

### If Expressions

An `if` expression is a list of `when` statements followed by a final expression used as the default when no `when` matches.

```yaml
if:
  - when:
      - ref: "isPositive"
      - ref: "n"
    then:
      lit: "positive"
  - when:
      - ref: "isZero"
      - ref: "n"
    then:
      lit: "zero"
  -
    lit: "negative"
```

## Name Resolution

- `ref` resolves identifiers in the current lexical environment.
- `val` introduces non-recursive bindings.
- `fn` introduces recursive bindings for functions.

## Errors (Minimal)

Evaluation may fail with errors such as:

- Unknown reference
- Wrong arity
- Invalid AST shape

The error representation is implementation-defined for now.

## Determinism & Cacheability

- Evaluation is deterministic and side-effect-free.
- Results can be cached by hashing the normalized AST and any provided input values.
