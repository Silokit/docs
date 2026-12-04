# SiloKit App Exception

> **DRAFT for legal review. Not in force.** No licence is granted by this file. SiloKit's `LICENSE`
> files say what applies today. [D23](../decisions.md#d23) **(B)**

**Version:** 0.1 draft, 4 December 2026

This is an additional permission under section 7 of the GNU Affero General Public License, version 3
(the "AGPL"). It is granted by the copyright holders of SiloKit for the SiloKit Software, in addition
to the AGPL.

## 1. Purpose

SiloKit is the skeleton of an application: an app is built on it and runs with it. This exception lets
the person who builds an app keep the app as their own work, under any licence they choose, open or
closed, for sale or not, while SiloKit itself and every change to it stay under the AGPL.

## 2. Definitions

- **"SiloKit Software"** means the code in the repositories of the SiloKit project, published by the
  copyright holders under the AGPL with this exception: the SDK, Core, modules, templates, adapters
  (including framework integrations) and tools, and any work based on them.
- **"Public Interfaces"** means the facade (`SiloKit\Core\SiloKit`), the interfaces, value objects and
  events of `silokit/module-core-contracts`, the contracts in `silokit/contracts` (schemas, operations,
  events), the configuration file `silokit.yaml`, the documented extension points of a framework
  integration, and the HTTP API, as each is documented for applications to use.
- **"Application"** means a work that uses the SiloKit Software only through the Public Interfaces,
  and that contains no part of the SiloKit Software and no work based on it. Code that a SiloKit
  template or tool generates into the application's own source directory (for example `src/MyApp/`)
  for the developer to change is part of the Application.
- **"Combined Work"** means an Application together with the SiloKit Software it uses, whether
  installed together, conveyed together, or run together to provide a service, including a service
  over a network.

## 3. The permission

You may convey, and let users interact with over a network, a Combined Work under terms of your choice
for the Application, without the AGPL applying to the Application, provided that:

1. **SiloKit stays under the AGPL.** The SiloKit Software in the Combined Work, including every change
   you make to it, remains under the AGPL with this exception, and you meet the AGPL's terms for it,
   including section 13: users who interact with the Combined Work over a network must be offered the
   source of the SiloKit Software you run, with your changes to it.
2. **The Application uses only the Public Interfaces.** It does not copy SiloKit code into itself, and
   does not depend on SiloKit internals that are not Public Interfaces.
3. **Notices are kept.** You keep SiloKit's copyright and licence notices, and state in the Combined
   Work's documentation or "about" information that it uses SiloKit under the AGPL with this exception.

## 4. What this permission does not cover

1. **Changes to SiloKit.** A modified SDK, Core, module, template or adapter is SiloKit Software, not
   an Application, wherever it is kept.
2. **Modules and templates offered to others.** A module or template made to be installed into other
   people's applications is SiloKit Software, under the AGPL and SiloKit's module marketplace rules,
   unless it is covered by a Commercial Licence. A module used only inside one Application, and not
   offered to others, is part of that Application.
3. **Competing foundations.** A work whose main purpose is to offer SiloKit's own capabilities to
   others (a fork or repackaging of the SDK, Core or modules as a framework, SDK or platform for
   building applications) is not an Application.

## 5. Other terms

- Removing this exception: anyone who conveys SiloKit Software may remove this additional permission
  from their copy, as AGPL section 7 allows. It then no longer applies to applications that use that
  copy.
- This permission adds to the AGPL and takes nothing away from it.
- Closed-source changes to SiloKit, and white-label or SaaS use without the AGPL's terms for SiloKit,
  need the Commercial Licence.

---

## Questions for the legal review

1. Is "uses only the Public Interfaces" a workable line in PHP, where an application and a library run
   in one process? Does it hold in the courts that matter (South Africa first)?
2. Is code a template generates into `src/MyApp/` safely the developer's, given it starts as SiloKit's?
3. Is section 4.3 (competing foundations) compatible with AGPL section 7, which allows additional
   *permissions*: it only narrows this permission, not the AGPL itself. Confirm.
4. Should framework integrations (the Symfony bundle) be Public Interfaces only for their documented
   extension points, as drafted?
5. Does this need a contributor's consent (the CLA) to apply to contributed code? (The CLA draft
   grants it.)
