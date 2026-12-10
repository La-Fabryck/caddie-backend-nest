# Glossary

Caddie is a shared shopping-list app. These are the domain nouns, owned by the database types in [`src/database/database-types.d.ts`](../src/database/database-types.d.ts). The Svelte app uses the same names in [`caddie-frontend-svelte/src/lib/response/`](https://github.com/La-Fabryck/caddie-frontend-svelte/tree/master/src/lib/response). Access and refresh cookies are documented in [`authentication-tokens.md`](authentication-tokens.md).

## Same word, different thing

- `User.name` is the account name. `Subscriber.name` is the pseudonym on one list (the `pseudonym` field when creating a list).
- An **item** is a line on a list. An **item type** is a label in one user's own catalog.
- A **subscriber** is a user's membership on a list.

## User

An account: unique `email` (stored lowercased), a bcrypt `password`, and `name`.

The account name is the profile name. The name other people see on a list is the subscriber pseudonym.

Owned by [`src/users/users/users.service.ts`](../src/users/users/users.service.ts). Table: [`migrations/20250215235722_init.ts`](../migrations/20250215235722_init.ts).

## List

A shared shopping list: `title`, `createdAt`, `updatedAt`, and `isArchived` (default `false`).

Seeing or changing a list requires a subscriber row for that user and that list. `isArchived` is a flag the client toggles; listing still returns archived lists.

Deleting a list deletes its items and subscribers in the same transaction. Share links go away through the foreign key (`onDelete: cascade`).

Owned by [`src/shopping/list/list.service.ts`](../src/shopping/list/list.service.ts). `isArchived`: [`migrations/20260926153700_list_is_archived.ts`](../migrations/20260926153700_list_is_archived.ts).

## Subscriber

A user's membership on one list. Creating a list writes the creator's subscriber row in the same transaction, using `pseudonym` as `Subscriber.name`. Joining through a share link does the same for the joiner.

One row per `(listId, userId)`.

DTO files spell this `Subcriber`: [`src/shopping/dto/create-subcriber.dto.ts`](../src/shopping/dto/create-subcriber.dto.ts) and [`src/shopping/dto/update-subcriber.dto.ts`](../src/shopping/dto/update-subcriber.dto.ts). The table and the `Subscriber` type use the full spelling.

Owned by [`src/shopping/subscriber/subscribers.service.ts`](../src/shopping/subscriber/subscribers.service.ts). Uniqueness: [`migrations/20261002153200_share_link_and_subscriber_unique.ts`](../migrations/20261002153200_share_link_and_subscriber_unique.ts).

## Item

A line on a list: `name`, `quantity` (default `1`), `isInCart` (default `false`), and an optional `itemTypeId`.

The name is unique case-insensitively inside that list. The same name may exist on another list.

Owned by [`src/shopping/item/item.service.ts`](../src/shopping/item/item.service.ts). Uniqueness: [`migrations/20260920100000_item_unique_name_per_list.ts`](../migrations/20260920100000_item_unique_name_per_list.ts). Quantity: [`migrations/20260422000000_items_quantity.ts`](../migrations/20260422000000_items_quantity.ts).

## Item type

A label in the acting user's catalog (`userId`). The label is unique case-insensitively for that user.

An item may point at one item type. Setting `itemTypeId` succeeds only when that type belongs to the current user. Deleting the type sets `itemTypeId` to null (`onDelete: set null`). List reads still join the label, so other members of the list can see a type that someone else attached.

Owned by [`src/shopping/item-type/item-type.service.ts`](../src/shopping/item-type/item-type.service.ts). Table and uniqueness: [`migrations/20260427120000_item_type.ts`](../migrations/20260427120000_item_type.ts).

## Share link

A join token for one list. A subscriber creates it; the token lasts 24 hours (`SHARE_LINK_TTL_MS` in the share-link service). The token is unique. A list may have more than one live link.

Joining with a token that exists and has not expired creates a subscriber. An unknown or expired token is 404. A user who already belongs to the list gets `SUBSCRIBER_ALREADY_JOINED`.

Owned by [`src/shopping/share-link/share-link.service.ts`](../src/shopping/share-link/share-link.service.ts). Table: [`migrations/20261002153200_share_link_and_subscriber_unique.ts`](../migrations/20261002153200_share_link_and_subscriber_unique.ts).
