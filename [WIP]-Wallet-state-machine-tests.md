WIP

# Wallet state machine tests

# Team Members

| Name             | GitHub Handle    | Focus |
| ---              | ---              | ---   |
| Ante Kegalj      | @akegalj         | 100%  |
| Matthias Benkort | @KtorZ           | 25%   |

# Current State

## Wallet unit tests

TODO

## Wallet integration tests

TODO

# State machine tests

## Motivation

`quickcheck-state-machine` is a Haskell library, based
on [QuickCheck](https://hackage.haskell.org/package/QuickCheck), for testing
stateful programs. The library is different from
the
[`Test.QuickCheck.Monadic`](https://hackage.haskell.org/package/QuickCheck/docs/Test-QuickCheck-Monadic.html) approach
in that it lets the user specify the correctness by means of a state machine
based model using pre- and post-conditions. The advantage of the state machine
approach is twofold: 1) specifying the correctness of your programs becomes less
adhoc, and 2) you get testing for race conditions for free.

The combination of state machine based model specification and property based
testing first appeard in Erlang's proprietary QuickCheck. The
`quickcheck-state-machine` library can be seen as an attempt to provide similar
functionality to Haskell's QuickCheck library.

## How it works

The rough idea is that the user of the library is asked to provide:

  * a datatype of actions;
  * a datatype model;
  * pre- and post-conditions of the actions on the model;
  * a state transition function that given a model and an action advances the
    model to its next state;
  * a way to generate and shrink actions;
  * semantics for executing the actions.

The library then gives back a bunch of combinators that let you define a
sequential and a parallel property.


### Sequential property

The *sequential property* checks if the model is consistent with respect to the
semantics. The way this is done is:

  1. generate a list of actions;

  2. starting from the initial model, for each action do the the following:

       1. check that the pre-condition holds;
       2. if so, execute the action using the semantics;
       3. check if the the post-condition holds;
       4. advance the model using the transition function.

  3. If something goes wrong, shrink the initial list of actions and present a
     minimal counterexample.

### Parallel property

The *parallel property* checks if parallel execution of the semantics can be
explained in terms of the sequential model. This is useful for trying to find
race conditions -- which normally can be tricky to test for. It works as
follows:

  1. generate a list of actions that will act as a sequential prefix for the
     parallel program (think of this as an initialisation bit that setups up
     some state);

  2. generate two lists of actions that will act as parallel suffixes;

  3. execute the prefix sequentially;

  4. execute the suffixes in parallel and gather the a trace (or history) of
     invocations and responses of each action;

  5. try to find a possible sequential interleaving of action invocations and
     responses that respects the post-conditions.

The last step basically tries to find
a [linearisation](https://en.wikipedia.org/wiki/Linearizability) of calls that
could have happend on a single thread.

### Example
TODO: go through an example based on https://github.com/advancedtelematic/quickcheck-state-machine/blob/master/README.md#example and/or https://github.com/advancedtelematic/quickcheck-state-machine/issues/246

## Difference from integration tests
## Difference from unit tests

# Milestones
A
B
C
D

# Annexes

| Link | Description |
| --- | --- |
| [BIP-0032](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) | Bitcoin proposal about Hierarchical Deterministic Wallets |
| [quickcheck-state-machine](https://hackage.haskell.org/package/quickcheck-state-machine) | quickcheck-state-machine package |
| [quickcheck-state-machine readme](https://github.com/advancedtelematic/quickcheck-state-machine#quickcheck-state-machine) | quickcheck-state-machine readme |
