# `Referee`
> ⚠️ This article is mainly for developer documentation as `Referee` is used only internally.

The referee is used by the [`protectAttributes`](Nilbog-class#protect-attributes) and [`protectClasses`](Nilbog-class#protect-classes) actions for rule interpretation and implementation. 

## Table of contents
- [Methods](#methods)
  - [`Referee.normalize(rule)`](#normalize)
  - [`Referee.filter(ruleset)`](#filter)
  - [`Referee.deliberate(ruleset, changed)`](#deliberate)
- [See also](#see-also)

## Methods
`Referee` is a static class and all methods are static (i.e., `Referee.method()`)

### <a id="normalize"></a>`Referee.normalize(rule)`

Normalizes rules to a standard design for less condition checking during rule interpretation.

#### Arguments
- `rule` (required) - A single rule, either the `allow` or `prevent` object.

#### Returns
- `rule` - Each property is either `true` (for everything) or an array (empty if input was `false`).
  - `rule.create`
  - `rule.delete`
  - `rule.modify`

### <a id="filter"></a>`Referee.filter(ruleset)`

Filters down to the specific attributes the observer watches on.

#### Arguments
- `ruleset` (required) - The ruleset. Currently only depends on the `prevent` side of things so omitting `allow` is fine.

#### Returns
- `string[]` - Array of attributes

### <a id="deliberate"></a>`Referee.deliberate(ruleset, changed)`
Of a list of changes, which need to be undone based on the ruleset?

#### Arguments
- `ruleset` (required)
- `changes` (required) - A list of changes
  - `changes.added` (optional, default: `[]`)
  - `changes.removed` (optional, default: `[]`)
  - `changes.modified` (optional, default: `[]`)

#### Returns
- `undo` - List of changes that need to be undone.
  - `undo.create` - Delete these
  - `undo.delete` - Recreate these
  - `undo.modify` - Revert this

## See also
- [Nilbog rulesets](Nilbog-class#rulesets)