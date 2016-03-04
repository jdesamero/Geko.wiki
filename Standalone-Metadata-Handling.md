[Main](/jdesamero/Geko/wiki) → [Standalone Development](Standalone-Development)

## Goal

The goal of this tutorial is to understand the Geko Framework metadata handling system and how it relates to entities. This system is useful in assigning arbitrary data to an entity without "polluting" it's table with random columns. This way, we can keep the table schema of an entity pretty stable and still have the full flexibility of assigning custom values to it.

The structure of the metadata table itself is (roughly) that of a key-value pair. It will also have a field that binds it to a particular entity (`entity_id`). We create a set of classes that is not that much different from our [Entity/Query/Manage/](Standalone-Define-Entity-Query-Manage-Classes)[Record](Standalone-Define-an-Entity-Record-Class) classes. We then bind the metadata entities to the "main" entity (which is one-to-many relationship).

We'll be following these steps:

1. [Define Entity Meta Related Classes](Standalone-Define-Entity-Meta-Related-Classes)
2. [Create Linkages to the Main Entity](Standalone-Create-Linkages-to-the-Main-Entity)
3. [Confirm Metadata is Being Saved](Standalone-Confirm-Metadata-is-Being-Saved)

## Troubleshooting

(Content to come...)

<table><tr><td>
<b>Previous Topic:</b> [[5.5. Implement Server-side Input Validation|Standalone-Implement-Server-side-Input-Validation]]
</td><td>
<b>Next Topic:</b> [[6.1. Define Entity Meta Related Classes|Standalone-Define-Entity-Meta-Related-Classes]]
</td></tr></table>

