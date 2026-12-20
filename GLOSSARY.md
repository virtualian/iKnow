# iKnow

iKnow reads the personal knowledge graph macOS builds about the person who uses the Mac, and shows what it holds, where each fact came from, and what reads it.

## Language

**Owner**:
The one person the graph is about: the entity it marks as the Mac account's user, whoever is actually reading iKnow.
_Avoid_: Current user, user, me, myself

### Where things live

**Graph**:
The personal knowledge graph macOS builds about the owner: the people, organisations, places, apps and calendar events it knows of, and the facts about them, live and retracted.
_Avoid_: Knowledge base, database, store (for the graph itself)

**Store**:
Any database iKnow reads, whether it holds the graph, a source app's own records or something derived from the graph.
_Avoid_: Database, file

**View**:
A computation the system registers over the graph and runs from time to time, reading some of its facts and producing an artifact.
_Avoid_: Derived product, job, consumer

**Artifact**:
A store a view writes, holding scores, rankings or copies of graph facts; it can outlive or lag behind the view that wrote it.
_Avoid_: Derived product, projection, cache

**Scorecard**:
An artifact of per-entity scores for how likely each entity is to be the owner's family, friend, partner, parent, sibling or child.
_Avoid_: Entity tagging, relationship tags, the graph's view of family

**Ingest**:
A feed that writes facts into the graph, such as Contacts, Photos face clusters, Calendar or Suggestions; a fact's provenance is the set of ingests that wrote it.
_Avoid_: Source, feed, importer

**Source app**:
An app whose own store iKnow reads to check graph facts against: Contacts, Photos, Calendar and Messages. An app can be a source app without being an ingest, and the other way round.
_Avoid_: Source, source store, origin

### Facts

**Fact**:
One thing the graph asserts about an entity: either a single value, or a group of facets that together say one thing, such as a phone number or a group's membership.
_Avoid_: Statement, triple, row, attribute

**Facet**:
One part of a fact that has several parts, such as the label on a phone number or one member of a group.
_Avoid_: Field, sub-fact, row

**Copied**:
A fact the graph took as it stands from a record an ingest supplied, judged from the graph's side only: a Photos face cluster counts as copied even though Photos made it by inference.
_Avoid_: Recorded, sourced, ground truth

**Inferred**:
A fact the system produced itself by computing, matching or guessing, such as a generated alias, a face matched to a contact without the owner naming it, or a scorecard score.
_Avoid_: Derived, predicted, recorded

### Retraction

**Retracted**:
A fact the graph no longer holds as live but still keeps in its archive, with the confidence and provenance it had while it was believed.
_Avoid_: Expired, deleted, removed

**Re-asserted**:
A retracted fact whose same value is live again for the same entity and property.
_Avoid_: Restored, duplicate

**Superseded**:
A retracted fact whose entity and property are live again with a different value.
_Avoid_: Replaced, updated

**Withdrawn**:
A retracted fact whose entity is still live but no longer has that property at all.
_Avoid_: Retracted (as a synonym), expired

**Vanished**:
A retracted fact whose entity is no longer live in the graph at all.
_Avoid_: Gone with the entity, orphaned
