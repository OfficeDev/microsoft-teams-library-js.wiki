I am working on a multi-stage journey to enable the [strictNullChecks](https://www.typescriptlang.org/tsconfig#strictNullChecks) TypeScript compiler option.

# Motivation
Enabling `strictNullChecks` will allow us to better leverage the type system in the language/compiler to prevent bugs. It will further enable developers to know when there is ambiguity or unexpected behavior in their code when they write it, rather than later when someone says the API isn't behaving as expected, or that the documentation is incomplete, etc.
You can [find](https://www.bing.com/search?q=typescript%20strictNullChecks%20why&qs=n&form=QBRE) many reasons why this option is a best practice.

# Logistics
Because enabling this triggers many violations across the codebase, enabling it will be a multi-checkin journey. I will enable `strictNullChecks` locally and work to fix all the errors it triggers one file at a time. If you are doing one of these pull requests, you will likely not see a change that actualyl enables `strictNullChecks` since it cannot be fully enabled/checked in until the very end (if you are seeing a change with this enabled, either I made a mistake and you should point it out or I'm at the very end of the journey and probably out having a party).

Ideally