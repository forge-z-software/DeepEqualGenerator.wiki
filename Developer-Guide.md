# DeepEqual Generator — Developer Guide

This document explains **what the generator produces**, **how it works**, and **why specific design choices were made**. It’s written to be practical and readable—so you can answer “what happens here?” without digging through the code.

---

## Table of Contents

1. [[What this is](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#what-this-is)](#what-this-is)
2. [[Quick start](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#quick-start)](#quick-start)
3. [[The big idea (why it’s fast)](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#the-big-idea-why-its-fast)](#the-big-idea-why-its-fast)
4. [[Core concepts & attributes](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#core-concepts--attributes)](#core-concepts--attributes)

   * [`[DeepComparable]` root marker](#deepcomparable-root-marker)
   * [`[DeepCompare]` per-member / per-type rules](#deepcompare-per-member--per-type-rules)
   * `CompareKind` (Deep / Shallow / Reference / Skip)
   * `ComparisonOptions` & `ComparisonContext`
5. [[What gets generated](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#what-gets-generated)](#what-gets-generated)
6. [[How members are picked & ordered](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#how-members-are-picked--ordered)](#how-members-are-picked--ordered)
7. [[How comparisons work by type](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#how-comparisons-work-by-type)](#how-comparisons-work-by-type)
8. [[Unordered collections & keys](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#unordered-collections--keys)](#unordered-collections--keys)
9. [Polymorphism & `object`-typed members](#polymorphism--object-typed-members)
10. [[Cycle detection](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#cycle-detection)](#cycle-detection)
11. [[Custom equality comparers](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#custom-equality-comparers)](#custom-equality-comparers)
12. [[Performance notes & trade‑offs](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#performance-notes--trade-offs)](#performance-notes--trade-offs)
13. [[File-by-file tour](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#file-by-file-tour)](#file-by-file-tour)
14. [[Recipes](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#recipes)](#recipes)
15. [[Gotchas & limits](https://chatgpt.com/c/68c748c0-53e8-832d-9ba8-df0be59334f3?model=gpt-5#gotchas--limits)](#gotchas--limits)

---

## What this is

**DeepEqual Generator** is a **build-time source generator** for C#. Mark a model as “deep-comparable,” and the generator emits a static helper with `AreDeepEqual(left, right)` that does a **field-by-field**, **property-by-property** equality check—**without reflection** at runtime【19†source】.

It supports:

* Strings with a configurable comparison (e.g., case-insensitive).
* Numerics (`float`, `double`, `decimal`) with epsilon tolerances and NaN handling.
* Arrays, spans (`Memory<T>`, `ReadOnlyMemory<T>`), enumerables, and dictionaries.
* Unordered (“bag”) comparisons with optional **key columns**.
* Interfaces/abstract types (polymorphic) and even `object`-typed members.
* Optional **cycle detection** for object graphs.
  All of these rules are centralized in small, reusable helper methods【26†source】【25†source】【27†source】.

---

## Quick start

```csharp
using DeepEqual.Generator.Shared;

[DeepComparable(
    OrderInsensitiveCollections = false,
    CycleTracking = true,
    IncludeInternals = false,
    IncludeBaseMembers = true)]
public sealed class Order
{
    public string Id { get; set; } = "";
    public List<OrderLine> Lines { get; set; } = new();
}

// Compare two orders
bool equal = OrderDeepEqual.AreDeepEqual(a, b);

// …or compare with options
var opts = new ComparisonOptions { StringComparison = StringComparison.OrdinalIgnoreCase };
bool equal2 = OrderDeepEqual.AreDeepEqual(a, b, opts);
```

* The `[DeepComparable]` attribute marks the root type and sets defaults (unordered collections, cycle tracking, etc.)【28†source】
* The generator emits `OrderDeepEqual` with three overloads of `AreDeepEqual(...)`【19†source】

---

## The big idea (why it’s fast)

1. **Code is generated per type**
   There’s no runtime reflection or slow “object-walking” logic. The generator emits direct property/field reads and tight loops. This gives the JIT room to inline aggressively【19†source】.

2. **Tight, allocation-free inner loops**
   For arrays, memory spans, and sequences, the generator uses manual loops (no LINQ), early length checks, and small “element comparer” structs. The `Invoke` method on those comparers is marked for **AggressiveInlining**/**AggressiveOptimization**【19†source】.

3. **Cheap checks first**
   Members are ordered so quick comparisons (null/reference equality, strings/enums/scalars) happen before deep/expensive ones. Early failures abort early【19†source】.

4. **Shared, specialized helpers**
   Highly tuned helpers handle strings, floating-point with epsilons, timestamps, unordered bags with hashing, etc. Those helpers encapsulate correctness and performance quirks in one place【26†source】.

5. **Polymorphism is pay‑as‑you‑go**
   We keep a thread‑safe registry of generated comparers and “warm up” only when needed. No dynamic overhead unless you actually compare through an interface or `object`【22†source】【26†source】.

---

## Core concepts & attributes

### `[DeepComparable]` root marker

Apply this to a class/struct to generate a `{TypeName}DeepEqual` helper and set defaults: unordered collections, cycle tracking, base-member inclusion, and whether to include `internal` members【28†source】.

**Important default nuance:** the *generator* reads only **explicit** named arguments from attributes. For example, while the attribute class sets `IncludeBaseMembers = true`, the generator treats it as **false unless you set it explicitly** on the attribute. If you want base members considered, write `IncludeBaseMembers = true` on `[DeepComparable]`【19†source】【28†source】.

### `[DeepCompare]` per-member / per-type rules

Use this on a *member* to control its comparison (overrides type defaults), or on a *type* to set how that type is compared wherever it appears. You can:

* Pick a `CompareKind` (Deep / Shallow / Reference / Skip).
* Mark a sequence as order-insensitive (bag semantics).
* Select members to include or ignore (for a type).
* Provide a custom `IEqualityComparer<T>` for a member or element type.
* Provide `KeyMembers` to match items in unordered collections by identity (e.g., `"Id"`)【20†source】【24†source】.

> Member-level settings **win** over type-level settings【20†source】.

### `CompareKind`

* **Deep**: walk into nested members.
* **Shallow**: call `.Equals` only.
* **Reference**: require the *same* object instance.
* **Skip**: ignore this member【24†source】.

### `ComparisonOptions` & `ComparisonContext`

* `ComparisonOptions` lets you set `StringComparison`, numeric epsilons, and whether NaNs are equal. It’s easy to pass options per call【27†source】.
* `ComparisonContext` carries those options and (optionally) tracks visited pairs to break cycles. Use `ComparisonContext.NoTracking` when you are sure graphs are acyclic and you want the absolute minimum overhead【25†source】.

---

## What gets generated

For each `[DeepComparable]` type *T*, the generator emits a **static** `TDeepEqual` class with:

* `AreDeepEqual(T left, T right)`
* `AreDeepEqual(T left, T right, ComparisonOptions options)`
* `AreDeepEqual(T left, T right, ComparisonContext context)`

Reference types get null/reference checks; value types compare directly. The code returns quickly on first mismatch【19†source】.

**Registration:** The generated static constructor registers deep-comparison functions per reachable user type with a global **registry** (`GeneratedHelperRegistry`). That registry is used for polymorphic comparisons (e.g., through interfaces). A small module initializer ensures the helper type is discoverable early【19†source】【22†source】.

---

## How members are picked & ordered

**Selection rules:**

* Public (and, if enabled, `internal`) **instance** properties with getters and no indexers.
* Non-static, non-const **fields** that aren’t compiler-generated or associated with a property.
* “Include list” wins; “ignore list” removes members.
* For value types, a self-reference field is skipped by default to avoid infinite recursion unless explicitly included.
* You can include base-class members if desired.
  All of this is computed at **build time**—no reflection at runtime【19†source】.

**Ordering:** Cheap checks first. Strings, enums, and primitives lead; arrays/collections and user objects come later. This reduces the average cost because most mismatches are caught early【19†source】.

---

## How comparisons work by type

Below are the effective rules the generator emits. The code paths are straightforward and branch-predictable.

### Universal fast paths

* `ReferenceEquals(left, right) => true` for reference types.
* `left is null || right is null => false` where applicable.
* Length/count checks before element-by-element loops【19†source】.

### Strings

Compared using `ComparisonOptions.StringComparison` via `ComparisonHelpers.AreEqualStrings`. Common cases like OrdinalIgnoreCase are handled with the framework comparers【26†source】.

### Enums

Use `EqualityComparer<T>.Default.Equals`【26†source】.

### Well-known structs

* `DateTime`: `Kind` and `Ticks` must match.
* `DateTimeOffset`: `Offset` and `UtcTicks` must match.
* `DateOnly`: `DayNumber` must match.
* `TimeOnly`: `Ticks` must match.
* `TimeSpan`: `Ticks` must match.
* `Guid`: `.Equals`.
  These rules are centralized and reused everywhere【26†source】.

### Floating-point & decimal

* Optional **epsilons** (`FloatEpsilon`, `DoubleEpsilon`, `DecimalEpsilon`) for absolute differences.
* `TreatNaNEqual` controls NaN semantics for float/double.
  All done through small helper methods that accept the `ComparisonContext`【26†source】【27†source】.

### Nullable<T>

Checks `HasValue` on both sides, then compares `.Value` using the same rules as above (including special-cases)【19†source】.

### Arrays (rank 1 and multi-dimensional)

* Rank 1 fast path with index loop.
* Multi-dimensional arrays enumerate indices with a tight counter loop.
* Optional **unordered** mode (bag semantics) supported (see next section)【26†source】【19†source】.

### `ReadOnlyMemory<T>` / `Memory<T>`

Compares spans element-by-element. No allocations, no boxing, tight CPU cache-friendly loops【26†source】【19†source】.

### `IEnumerable<T>` sequences

Two main modes:

* **Ordered**: enumerate both and compare element-by-element.
* **Unordered**: treat as a multiset/bag (see next section)【26†source】【19†source】.

### Dictionaries

Supports both `IReadOnlyDictionary<TKey,TValue>` and `IDictionary<TKey,TValue>`:

* Compare counts, ensure all keys exist, then compare values using the appropriate element comparer (including deep comparison).
  A generic fallback helper handles “any dictionary-like object”【26†source】【19†source】.

### Plain value types & “other” references

* Value types with no special handling use `.Equals`.
* For user-defined objects, deep compare is used.
* For `object` and some interface/abstract cases, see the **Polymorphism** section【19†source】.

---

## Unordered collections & keys

When order doesn’t matter, we need to match elements between two bags. The generator picks the most efficient strategy it can, automatically:

1. **Hash-count strategy (fastest)**
   If elements are **“hash-friendly”** (e.g., strings, enums, most primitives, DateTime/DateTimeOffset), we build a frequency map and compare counts. This is O(n) average and avoids pairwise scans. The code picks an equality comparer consistent with your options (e.g., case-insensitive strings)【26†source】【19†source】.

2. **Keyed matching (for object elements with identity)**
   If you provide `KeyMembers` (e.g., `"Id"` or `{ "Id","Region" }`), we group both sides by key and then compare **within a key** using deep comparisons. This avoids cross-key mixing and reduces worst-case checks. (Composite keys are supported up to **7** members)【19†source】【20†source】.

3. **Pairwise scan (fallback)**
   If hashing isn’t safe and no keys are provided, we do a controlled O(n²) match with a small `matched[]` bitmap. This is simple and correct for small/medium lists. For large collections, prefer **keyed** or **hash-friendly** paths【26†source】【19†source】.

You can control unordered behavior per member with `[DeepCompare(OrderInsensitive = true)]`, or set a default at the root with `[DeepComparable(OrderInsensitiveCollections = true)]`. Member-level settings win【20†source】【28†source】.

---

## Polymorphism & `object`-typed members

Two related cases:

### 1) Interface/abstract declarations (known generic type at compile time)

We use `ComparisonHelpers.DeepComparePolymorphic<T>(left, right, context)` which:

* Rejects different runtime types.
* Asks the **registry** for a generated comparer for that exact runtime type.
* If none is registered yet, **warms up** by loading the helper and forcing its static constructor, then tries again.
  If there’s still no comparer, it falls back to `Equals`【26†source】【22†source】.

### 2) Members declared as `object`

We use `DynamicDeepComparer.AreEqualDynamic`. It:

* Handles strings, floats/doubles/decimal with the correct helpers.
* Detects and compares arrays, non-generic `IDictionary`, generic `IDictionary<string,object?>`, and non-generic `IEnumerable`.
* Consults the **registry** first (if both sides have the same runtime type and a generated comparer exists).
  This gives you robust “dynamic shape” equality without reflection【21†source】【22†source】.

---

## Cycle detection

When enabled on the root, the generated code tracks visited **reference pairs** `(leftRef, rightRef)` in a small hash set, and **short-circuits** on revisits. This prevents infinite recursion in graphs with parent↔child loops. It pushes a pair on entry and removes it on exit. Use `ComparisonContext.NoTracking` if you don’t need this (pure trees) and want to save a tiny bit of overhead【25†source】【19†source】.

---

## Custom equality comparers

Sometimes a `.NET` default isn’t what you need. You can plug in your own `IEqualityComparer<T>` for a member or for a type:

```csharp
public sealed class CaseInsensitive : IEqualityComparer<string>
{
    public bool Equals(string? a, string? b)
        => string.Equals(a, b, StringComparison.OrdinalIgnoreCase);
    public int GetHashCode(string s)
        => StringComparer.OrdinalIgnoreCase.GetHashCode(s);
}

public sealed class Product
{
    [DeepCompare(ComparerType = typeof(CaseInsensitive))]
    public string? Sku { get; set; }
}
```

The generator creates an instance of your comparer and uses it (make sure it has a public parameterless ctor, or is a struct). For collections of `T`, it will either:

* Use your comparer directly when comparing the element values; or
* Wrap it in a tiny `IElementComparer<T>` struct so deep-compare code can pass the `ComparisonContext` through consistently【20†source】【19†source】【23†source】.

---

## Performance notes & trade‑offs

* **No reflection in hot paths**: All member access is generated code. Reflection appears only in the registry warm-up path and only when you compare via interfaces/`object`【19†source】【22†source】.
* **Inlining-friendly**: Small, sealed helpers; comparer `Invoke` methods are aggressively inlined/optimized【19†source】.
* **Cache locality**: Array/memory comparisons use index loops over spans【26†source】.
* **Early outs**: Null checks, length checks, and member ordering reduce average work【19†source】.
* **Hash vs. pairwise**: Unordered comparisons choose hashing when safe; otherwise pairwise with a bitmap. If you know item identity, provide keys to avoid O(n²)【26†source】【19†source】.
* **Compile-time caches**: The generator itself keeps per-compilation caches (symbols, schemas, etc.) to speed **builds**; this doesn’t affect runtime【19†source】.

---

## File-by-file tour

* **DeepEqualGenerator.cs** — the source generator. Scans for `[DeepComparable]`, computes reachable types, generates the `*DeepEqual` helper, and emits member-by-member deep-compare code (including struct comparers for elements). Also sets up the static registration block and module initializer【19†source】.

* **DeepCompareAttribute.cs** — attribute to override comparison rules on **members** or **types**: kind, order-insensitivity, include/ignore lists, `ComparerType`, and `KeyMembers`. Member-level wins over type-level【20†source】.

* **DynamicDeepComparer.cs** — robust fallback for `object`-typed members and heterogeneous containers (arrays, dictionaries, non-generic enumerables). Consults the generated registry when possible【21†source】.

* **GeneratedHelperRegistry.cs** — thread-safe map from runtime `Type` → `(object,object,context) -> bool`. Handles “do we have a comparer?”, negative caching (remembering misses), and **warm-up** (force-running a generated helper’s static constructor)【22†source】.

* **IElementComparer.cs** — tiny interface used inside loops to compare elements while carrying the `ComparisonContext`. Generated comparers implement this as small `readonly struct`s for zero allocations and inlining【23†source】.

* **CompareKind.cs** — enum for Deep/Shallow/Reference/Skip. Used by attributes and the generator【24†source】.

* **ComparisonContext.cs** — options + (optional) cycle tracking with a visited set of reference pairs. Provides `Enter/Exit` guards. Includes `NoTracking` for ultra-fast comparisons when graphs are known to be acyclic【25†source】.

* **ComparisonHelpers.cs** — all the shared logic: strings, floats/doubles/decimal with epsilons, strict date/time comparers, array/sequence/dictionary algorithms (ordered & unordered), Memory/ReadOnlyMemory loops, polymorphic dispatch, and “get comparer for hashing”【26†source】.

* **ComparisonOptions.cs** — per-call knobs: `StringComparison`, `TreatNaNEqual`, and epsilons for `double`, `float`, and `decimal`. Defaults are strict equality (epsilons zero) and NaN==NaN for floats/doubles【27†source】.

* **DeepComparableAttribute.cs** — marks a root type and sets defaults like `OrderInsensitiveCollections`, `CycleTracking`, `IncludeInternals`, and `IncludeBaseMembers` (remember to set explicitly for the generator)【28†source】.

---

## Recipes

### Case-insensitive strings everywhere

```csharp
var opts = new ComparisonOptions {
    StringComparison = StringComparison.OrdinalIgnoreCase
};
bool eq = OrderDeepEqual.AreDeepEqual(a, b, opts);
```

Strings follow `ComparisonOptions.StringComparison`【26†source】【27†source】.

### Tolerant floating-point comparison

```csharp
var opts = new ComparisonOptions {
    DoubleEpsilon = 1e-9,
    FloatEpsilon = 1e-6,
    TreatNaNEqual = true
};
bool eq = TelemetryDeepEqual.AreDeepEqual(a, b, opts);
```

Applies to all `double`/`float` members unless you override with a custom comparer【26†source】【27†source】.

### Ignore volatile fields

```csharp
[DeepCompare(IgnoreMembers = new[] { "UpdatedAt", "LastAccessed" })]
public sealed class Session { /* … */ }
```

Only affects the annotated type【20†source】.

### Unordered list of objects matched by ID

```csharp
public sealed class Customer { public string Id { get; set; } = ""; public string Name { get; set; } = ""; }

public sealed class Batch
{
    [DeepCompare(OrderInsensitive = true, KeyMembers = new[] { "Id" })]
    public List<Customer> Customers { get; set; } = new();
}
```

Elements are bucketed by `Id`, then deeply compared inside each bucket【20†source】【19†source】.

### Speed through acyclic graphs

If you’re certain the object graph has no cycles:

```csharp
bool eq = RootDeepEqual.AreDeepEqual(a, b, ComparisonContext.NoTracking);
```

This avoids the visited-pair set entirely【25†source】.

### For giant unordered primitive lists

Leave elements hash-friendly (`string`, enum, ints, date/time) so the bag comparison uses O(n) hashing rather than O(n²) scans. If your elements are objects, provide `KeyMembers`【26†source】【19†source】.

---

## Gotchas & limits

* **Base members:** explicitly set `IncludeBaseMembers = true` on `[DeepComparable]` if you want base-class members included. The generator treats it as false unless present【19†source】【28†source】.
* **`ComparerType` requirements:** must implement `IEqualityComparer<T>` for the exact `T` and be instantiable via `Activator.CreateInstance` (parameterless or struct)【19†source】【20†source】.
* **`KeyMembers` cap:** composite keys up to **7** members are supported. Over that, it falls back to non-keyed matching【19†source】.
* **Unordered without hash/key:** pairwise O(n²) matching is correct but can be slow for very large lists—prefer keys or hash-friendly element types【26†source】.
* **Date/time semantics:** comparisons are *strict* (e.g., `DateTime.Kind` must match). If you need tolerance or normalization, use custom comparers【26†source】.
* **Polymorphic fallback:** if no generated comparer exists for a runtime type (and warm-up can’t find one), we fall back to `Equals`. If you need deep comparison there, mark that type `[DeepComparable]`【26†source】【22†source】.

---

## Why these choices?

* **Generated code over reflection:** predictable branches, inlining, no allocations; reflection-based deep-equals is flexible but slow. Codegen gives you both flexibility (via attributes) and speed【19†source】.
* **Context-aware element comparers:** using our own `IElementComparer<T>` lets inner loops see `ComparisonContext` (string comparison, epsilons) without global state【23†source】【26†source】.
* **Cycle tracking is opt-in per call/site:** you shouldn’t pay for it if you don’t need it. Hence `ComparisonContext.NoTracking`【25†source】.
* **Registry + warm-up for polymorphism:** gives you deep equality through interfaces and `object` **without** forcing everyone to pay for module initialization or reflection up front【22†source】【26†source】.

---

If anything in the code is still unclear, jump to the corresponding file in the “File-by-file tour” and cross-check the described behavior with the implementation and inline comments. The core behavior is concentrated in the generator (`DeepEqualGenerator.cs`) and the shared helpers (`ComparisonHelpers.cs`)【19†source】【26†source】.
