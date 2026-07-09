# Easement Seals

Easement Seals are the main binding item in Servant.

## Easement Seal

Item ID:

```text
servant:seal
```

The legacy item ID remains supported:

```text
servant:servant_seal
```

## Reinforced Easement Seal

Item ID:

```text
servant:reinforced_seal
```

The Reinforced Easement Seal is used to upgrade a bound Servant into an Assistant.

## Binding

Use an Easement Seal on a prisoner to bind them.

The Seal becomes linked to that specific Servant and is stored in the Servant's dedicated Seal slot.

## Linked Seal Tooltip

Linked Seals display:

- enchantment glint;
- linked Servant name;
- linked Servant UUID when advanced tooltips are enabled.

## Seal Removal

If the linked Seal is removed from the special Seal slot, the Servant becomes suspended.

Suspended Servants do not:

- work;
- follow;
- guard;
- patrol;
- produce resources;
- use a Workbench;
- obey normal orders.

Returning the correct linked Seal reactivates the Servant.

## Ownership Transfer

A linked Seal can transfer ownership.

The Servant must be loaded. If the Servant is not loaded, the transfer is refused and the Seal is not consumed.

Assistant transfers still respect the one-Assistant-per-player limit.
