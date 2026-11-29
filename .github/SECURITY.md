# Security Policy

## Supported Versions

Only the latest version on the `main` branch is supported. The browser extensions are generated from the CSV files in this repository, so fixes are made here and shipped in the next extension release.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues, discussions or pull requests.

Instead, report them privately using GitHub's [private vulnerability reporting](https://github.com/coliff/sender-brand-icon-avatars-for-email/security/advisories/new) (the **Report a vulnerability** button on the [Security tab](https://github.com/coliff/sender-brand-icon-avatars-for-email/security)).

Please include as much of the following as you can:

- A description of the issue and its potential impact
- Steps to reproduce, or a proof of concept
- The affected file(s), CSV entries or extension (Gmail or Proton Mail) and browser

## What to Expect

This is a small project maintained in spare time, so please allow a reasonable amount of time for a response. You can expect an acknowledgement of your report, an update once it has been assessed, and credit in the advisory once a fix is released (unless you prefer to remain anonymous).

## Scope

Examples of issues we'd like to hear about:

- CSV entries that could inject unintended CSS into the email client, for example to hide content, spoof the interface or leak data
- Icon matching that could make a phishing email appear to come from a trusted brand

General bugs, such as a missing or wrong icon, should be reported as a normal [issue](https://github.com/coliff/sender-brand-icon-avatars-for-email/issues).
