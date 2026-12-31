# Middle Path fixture

A placeholder for a small repository that the
[Middle Path](https://github.com/mlutton/middle-path) factory is meant to build
against, in its own tests and in a fresh-clone run. Middle Path does not use it
yet.

## Why it exists

A factory that has only ever built one product on one machine has not been
shown to work. This repository is the second product, deliberately tiny, so
that a clone of Middle Path on a machine that is not the author's can run one
work order end to end here, with no hand steps, and the record shows every row.
That run is the definition of shipped.

## What it will hold

The shape is settled when the kit is copied into Middle Path, not before, so
that it reflects what the scripts need rather than a guess. The intent:

- one small source module with a defect a work request can name;
- one test that fails before the fix and passes after it, so red-before-green
  is observable from the run log;
- a preflight that runs in seconds;
- nothing else.

Until then this README is the whole repository.
