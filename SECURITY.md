# Security Policy

## Security Model

XMLUnit's primary use case is running tests against code that creates or transforms XML. As such it expects to be used
on trusted inputs in general.

This means there will always be ways to enable insecure practices that - for example - enable XML External Entity (XXE)
attacks. The defaults should be set up to prevent this, but there may be good reasons to disable the safety net for
trusted inputs.

When using XMLUnit as an embedded library for different use cases you need to ensure it is not used to process untrusted
inputs.

## Supported Versions

Currently only the very latest version of XMLUnit.NET is supported, we don't backport patches to older versions.

## Reporting a Vulnerability

Please use https://github.com/xmlunit/xmlunit.net/security to report security vulnerabilites.

This project is run by volunteers. Please understand it may take time until you get any response - and there is no bug bounty program of any kind.
