# Harness Sketch

Describe Juno's role and task: Juno checks a customer's returned translation file against the source survey before import, and shows the consultant only the rows that need fixing.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
The source survey strings, the returned file, the last accepted round, and the do-not-translate list. It doesn't see respondent data or other customers' files.

## 02 · Tools
It can check the file, suggest fixes, export a fix list, and import clean rows into a sandbox. It can't machine-translate, email anyone, or touch the live survey.

## 03 · Loop
One pass of code checks, then up to 3 tries at the flagged rows. If the file can't be read, it stops and asks for a new one.

## 04 · Memory
It remembers the last accepted round and the consultant's "not an issue" overrides for that survey and language. Nothing carries across customers.

## 05 · Permissions
Reading and suggesting fixes happen automatically. Importing into the sandbox needs the consultant's OK, and publishing to the live survey is blocked.

## 06 · Verification
Every suggested fix is re-checked before it's shown, and anything that fails is labeled "Needs review" instead of being dropped.
