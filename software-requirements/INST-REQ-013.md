# INST-REQ-013

## Requirement

The build shall fix its inputs: NSIS 3.13 files pinned by hash, `SetDateSave off`, a fixed compressor and dictionary size, a sorted file list, no build date or time macros, one Unicode setting, `-NOCONFIG` among the pinned compile flags, so that no `nsisconf.nsh` outside the checkout is read (ecosystem#166), pinned plugin hashes, stock plugins only (the full list is INFERRED from reviewer r5).

## Decision

D-R5-2, D-R1-2

## Priority

M

## Method

I

## Architecture

ARCH-2

## TestID

[[INST-TC-010]]

## Status

specified
