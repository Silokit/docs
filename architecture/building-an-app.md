# Building an app: the SDK is the skeleton [[D24](../decisions.md#d24)]

> Part of the SiloKit project docs. Authority: v12 (product vision) → amended by v12.1.1 (engineering) → ratified decisions. See [README](../README.md).  Marker: **(B)** blocked on legal review.

```
IDEA → NEW PROJECT → INCLUDE SDK → SKELETON → BUILD ON → SCALE
```

1. The vibe coder describes the idea to a Coding Agent.
2. The agent runs `silokit create my-faka --template market --country ZA --frontend flutter,web,whatsapp`.
   That creates a new project which depends on **one package**, `silokit/module-core` [[D7](../decisions.md#d7)].
3. **The skeleton** comes from the SDK: auth, Silo context, Policy, Audit, database, API, payments,
   tests, deploy and scaling. It works and passes tests from the start. The AI doesn't invent any of it.
4. The agent builds features, UI and logic **only in `src/MyApp/`**. It never edits `vendor/`, Core or
   module code. Custom needs become a custom module or template.
5. The app ships and scales on the same skeleton, with no rebuild.

**What shapes the skeleton:**
- **Template:** Market, Stokvel, Clinic, Taxi, Church, Tutor, Bus, or blank.
- **Country:** for ZA, PayFast, EcoCash, M-Pesa, POPIA, Zulu + English.
- **Frontends:** chosen at create time.
- Templates list their optional modules in `silokit.yaml`. `silokit module install` updates
  `composer.json`, so the user never adds module packages by hand [[D7](../decisions.md#d7)].

**Facade [[D6](../decisions.md#d6)]:**
```php
use SiloKit\Core\SiloKit;                          // the only import
$kit = new SiloKit(siloId: 'SILO-MY-FAKA-ZA');     // requested Silo; trusted only after resolution (§3.2)

$kit->catalog->list();                             // mandatory capabilities: direct properties
$kit->orders->create([...]);
$kit->security->listThreats();

$kit->extension('domain')->register('my-faka.co.za');  // optional modules: canonical
$kit->domain->register('my-faka.co.za');               // v12 alias of the line above; throws ModuleNotInstalled if absent
$kit->modules()->install('stokvel');                   // privileged: Policy + Audit
```
Importing a module class directly, or running `composer require silokit/module-*` by hand, fails CI.

**Agent discovery:**
- Every root, Core and module has `SKILL.md` and `AGENTS.md`.
- `silokit/mcp` exposes create, module install, domain, deploy, security scan and agent check as tools.
- `composer.json` carries `silokit` metadata, and `docs/prompts/` holds the prompt library.
- **Check before build:** agents read `contracts/`, `SKILL.md`, `AGENTS.md` and `silokit.yaml` first.

---
