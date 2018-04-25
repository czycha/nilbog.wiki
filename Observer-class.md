# `Observer` class

This class wraps around the document's native [`MutationObserver`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) class to provide enhanced functionality as well as Nilbog-specific methods. 

`Nilbog` instances return an `Observer` on [prevent and protect methods](Nilbog-class#methods).

## Table of contents
- [Methods](#methods)
  - [`new Observer(selector, parent, observerParams, fn, ...extras)`](#constructor)
  - [`#matches(el)`](#matches)
  - [`#connect()`](#connect)
  - [`#disconnect()`](#disconnect)
  - [`#operate(fn)`](#operate)
  - [`#equals(other)`](#equals)
- [Properties](#properties)

## Methods

### <a href="constructor"></a>`new Observer(selector, parent, observerParams, fn, ...extras)`
Creates a new `Observer` instance.

#### Arguments
- [`selector`](Nilbog-class#selectors) (required) - Elements matching this will have operations performed on observation.
- `parent` (required) - Element to watch on. If this element is destroyed, observation will cease.
- `observerParams` (required) - Parameters used when initiating `MutationObserver`. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver#MutationObserverInit).
- `fn` (required) - Function to be called on observation. Bound to `Observer` instance. First argument is an array of [`MutationRecord`](https://developer.mozilla.org/en-US/docs/Web/API/MutationRecord).
- `extras` (optional) - Rest of parameters are collected into an array and stored.

### <a href="matches"></a>`observer.matches(el)`
Checks if element matches selector.

#### Arguments
- `el` (required) - DOM element to check

#### Returns
- `boolean` - Does the element match the stored selector?

### <a href="connect"></a>`observer.connect()`
Starts observation if not already observing.

### <a href="disconnect"></a>`observer.disconnect()`
Suspends observation if already observing.

### <a href="operate"></a>`observer.operate(fn)`
Suspends observation to perform function. Resumes observation when done.

#### Arguments

- `fn` (required) - Function to call once observation is suspended. Bound to `Observer` instance.

#### Returns
- Whatever `fn` returns.

### <a href="equals"></a>`observer.equals(other)`
Is this the same instance of another observer?

#### Arguments
- `other` (required) - Other observer

#### Returns
- `boolean` - Same instance?

## Properties
- `selector`
- `observer` (`MutationObserver`)
- `parent`
- `params`
- `connected` (`boolean`) - Is the observer currently connected?
- `extras`
- `uid` (`string`) - Unique identifier