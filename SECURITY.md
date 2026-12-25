# Security

> **Do not open a public issue for a security problem.**
> A public issue is a disclosure. Use the private channel below instead.

## Reporting a vulnerability

Email **security@piperuntime.com** with:

- what the problem is, and what an attacker gains from it;
- the version or the commit it was found in;
- how to reproduce it.

You will get an acknowledgement. A fix is coordinated with the operator
before it is published, and the reporter is credited unless they ask not to
be.

## What is in scope

- this repository, at the version it is published in;
- the build and the CI of this repository: a workflow that runs with the
  permissions of the token it is given is a vulnerability of this repository.

## What is not a vulnerability

- a finding that needs credentials nobody but the operator has;
- a crash on malformed input that the caller controls and can already
  trigger deliberately;
- a missing hardening flag with no demonstrated impact;
- anything covered by this repository's own threat model, described in its
  documentation.

## Secrets

If a secret is committed by accident, **rotate it first**, then remove it
from the history. A revoked secret is a non-event; an exposed one is not.

Report it privately. Do not open an issue, even one that is immediately
closed.
