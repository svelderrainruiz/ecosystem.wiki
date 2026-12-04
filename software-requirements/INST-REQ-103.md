# INST-REQ-103

## Requirement

The installer shall, when a run with a window that is not the elevated copy starts without a signer fingerprint (a double click), ask for the 64 hex digits on a page shown before every other page, keep that page with a box naming the problem while the typed value is malformed, apply [[INST-REQ-001]], 002, 003 and 067 to the typed fingerprint as to a given one (a No or a refusal ends the run with exit code 3), and hand it to the elevated copy; a given malformed fingerprint, a silent run and the elevated copy are refused as before.

## Decision

D-R4-1

## Priority

M

## Method

T

## Architecture

ARCH-1, ARCH-5

## TestID

[[INST-TC-059]]

## Status

specified
