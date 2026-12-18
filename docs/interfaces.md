# Domo Interfaces

This document defines the architectural boundaries for `@dashkite/domo`, a programmatic HTML and SVG DOM tree construction library.
For complete function signatures, polymorphic dispatch forms, and examples, read [Reference](reference.md) and the package [README](../README.md).

## Public Interface

The public interface comprises all exports from `@dashkite/domo` (`src/index.coffee`, also reachable via the `./*` package export map as `@dashkite/domo/index`).
Callers at this boundary are untrusted.
Public entry points MUST validate preconditions upon invocation and fail fast on contract violations, normalizing attributes and escaping raw text strings before injecting content into native DOM elements.

- **[`HTML`](reference.md#html)** (exported as both default export and named export `HTML`): Namespace for constructing and parsing standard HTML5 DOM nodes:
  - [`HTML.tag`](reference.md#tag): Polymorphic element builder dispatched via `@dashkite/generic` that accepts an element tag name together with optional attribute maps and child content (strings, `Node` instances, renderable values, nullish values, or nested arrays), normalizes collapsed dashed and boolean attributes, escapes string children against cross-site scripting, and returns a native DOM `Element`.
  - [`HTML.el`](reference.md#el): Higher-order factory accepting an element `name` and returning a pre-bound tag builder function that forwards polymorphic attribute and content arguments to `HTML.tag`.
  - [`HTML.parse`](reference.md#parse): Parses a raw HTML markup string via `Document.parseHTMLUnsafe` and returns an array of initialized DOM `Element` nodes.
  - **Pre-Bound HTML5 Tag Builders** (`HTML.a` through `HTML.video`): Standard W3C HTML5 element builders generated via `HTML.el` and attached directly onto `HTML` (including `HTML.div`, `HTML.section`, `HTML.article`, `HTML.span`, `HTML.form`, `HTML.button`, `HTML.slot`, and all conforming HTML5 tags).
- **[`SVG`](reference.md#svg)** (named export `SVG`): Namespace for constructing and parsing Scalable Vector Graphics DOM structures:
  - [`SVG.parse`](reference.md#parse-1): Parses a raw SVG markup string into an array of DOM `Element` nodes.
  - **Pre-Bound SVG2 Tag Builders** (`SVG.a` through `SVG.vkern`): Standard W3C SVG2 element builders generated via `HTML.el` and attached directly onto `SVG` (including `SVG.svg`, `SVG.g`, `SVG.path`, `SVG.circle`, `SVG.rect`, `SVG.line`, `SVG.linearGradient`, and all conforming SVG2 tags).

## Boundary Evolution

Boundaries remain fluid during active development.
Developers and agents MAY expand or reorganize public exports and introduce internal module boundaries provided they update the Contract Triad in lockstep:

1. **Update Code**: Enforce strict boundary precondition checks on all public entry points, and strip duplicate defensive guards from any newly extracted internal helper modules.
2. **Update Tests**: Add or update boundary precondition rejection tests and postcondition assertions in the corresponding test module while keeping `test/index.coffee` as a concise coordinator.
3. **Update Documentation**: Update both `docs/interfaces.md` and `docs/reference.md` so architectural boundaries and formal signatures remain synchronized with the implementation.
