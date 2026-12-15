---
title: "Item linking"
type: explainer
line: "How n8n remembers which input item each output item came from, so a later step can reach back to an earlier one."
topic: "Automation"
tags: [n8n, data, expressions]
aliases: ["n8n item linking", "paired items", "linked items"]
related: []
updated: 2026-11-01
---

# Item linking

_How n8n remembers which input item each output item came from, so a later step can reach back to an earlier one._

Item linking is how [n8n](n8n.md) ties each output item to the input items it came from. A later step can then reach back to an earlier item ([n8n, n8n's automatic item linking](https://docs.n8n.io/data/data-mapping/data-item-linking/item-linking-concepts/#:~:text=n8n%27s%20automatic%20item%20linking), [Item linking example](https://docs.n8n.io/data/data-mapping/data-item-linking/item-linking-concepts/#:~:text=Item%20linking%20example)). In n8n, an item is one piece of data, a node is one step, and a workflow is a chain of steps. The [n8n](n8n.md) note has the full list of terms.

## What it gives you

n8n can link an item in one node back several steps, though the item order changed. In n8n's example, the node that sorts movies alphabetically can read the linked item in the node that gets famous movie actors ([n8n, Item linking example](https://docs.n8n.io/data/data-mapping/data-item-linking/item-linking-concepts/#:~:text=Item%20linking%20example)).

## How n8n links items on its own

If a node does not say how to link its inputs to its outputs, n8n tries to guess ([n8n, n8n's automatic item linking](https://docs.n8n.io/data/data-mapping/data-item-linking/item-linking-concepts/#:~:text=n8n%27s%20automatic%20item%20linking)):

- One input, one output: the output links to the input.
- One input, several outputs: all outputs link to that input.
- Several inputs and outputs: if you keep the input items but reorder or drop some, n8n links the right ones. If the counts are equal, it links in order (output 1 to input 1, and so on).
- Counts that differ, or completely new items: n8n cannot link them. If the node does not handle linking, n8n shows an error.

## Reaching an earlier node's items

An expression (a small piece of code that reads a value from an earlier step) can use `$().all()` returns an array (a list) of a node's output items, and `$().first()` returns its first item. Both take an optional output branch (which of the node's outputs to read) and an optional run (which time the node ran). Both count from 0, and both default to 0 ([n8n, $(](https://docs.n8n.io/code/builtin/output-other-nodes/#:~:text=%24%28))).

## Sources

- [How items link through workflows | Build | n8n Docsx-twitterdiscordlinkedinyoutube](https://docs.n8n.io/data/data-mapping/data-item-linking/item-linking-concepts/), n8n, 2026-10-27
- [Nodeoutputdata | Build | n8n Docsx-twitterdiscordlinkedinyoutube](https://docs.n8n.io/code/builtin/output-other-nodes/), n8n, 2026-10-27
