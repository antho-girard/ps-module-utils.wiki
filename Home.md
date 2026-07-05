# PS Module Utils

A library that makes **PrestaShop module configuration quick and easy to develop**, plus a set of
useful tools (money handling, install helpers, logging).

> ⚠️ **v4 is currently a pre-release (`4.0.0-beta.1`).** The API is feature-complete and validated on
> PrestaShop 9.0.2, but may still change before the stable release, and it is not yet fully
> battle-tested. Opt in explicitly: `composer require anthogirard/ps-module-utils:^4.0@beta`.

Two documentation sets are maintained:

## 📗 [v4 — current (beta)](v4-Home)

Native **PrestaShop 9 / PHP 8**. Attribute-driven configuration (`#[ConfigKey]` + Symfony
`#[Assert]`), a deterministic serializer, and port/adapter install helpers. **Start here for new
modules.** Published as a pre-release — see the note above.

## 📘 [v2 & v3 — classic](v3-Home)

The classic API. **v2** targets PrestaShop 8; **v3** is its port to PrestaShop 9 (same API). This
documentation applies to both.

## 🔀 [Migrating v3 → v4](Migrating-v3-to-v4)

API changes and the data-compatibility guarantee when you upgrade an existing module.

---

> Pick your version in the sidebar. Unless you maintain an existing v3 module, use **v4**.
