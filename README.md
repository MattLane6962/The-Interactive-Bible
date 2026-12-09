# Biblical Knowledge Graph
## From Cross-References to an Interactive Scripture Network



### Project Concept, Architecture, Data Model, and Future Vision

---

# Executive Summary

The Bible is often read as a collection of books arranged in historical order, but it can also be understood as a deeply interconnected network of references, symbols, themes, prophecies, fulfillments, and theological concepts.

Traditional study Bibles expose some of these relationships through footnotes and cross-reference systems. However, modern data modeling techniques make it possible to represent Scripture as an interactive knowledge graph where verses, people, locations, events, themes, and symbols are all connected.

This document proposes an MVP (Minimum Viable Product) architecture for a Bible knowledge graph capable of visualizing and exploring these connections.

---

# Origin of the Idea

During Bible study, a discussion centered around the way the New Testament continually references the Old Testament.

One example is Jesus' statement in John 3:14:

> "Just as Moses lifted up the serpent in the wilderness, so must the Son of Man be lifted up."

This statement explicitly connects:

- Numbers 21 (Bronze Serpent)
- John 3 (Jesus' Crucifixion)

Rather than treating these passages as isolated texts, they can be understood as linked narrative components.

This raises a question:

> What if Scripture were represented as a self-referencing wiki or knowledge graph rather than a traditional book with footnotes?

---

# Core Insight

The Bible may be one of the world's largest naturally occurring knowledge graphs.

Connections exist between:

- Prophecies and fulfillments
- Symbols and interpretations
- Events and antitypes
- Covenants and covenant renewals
- Individuals and archetypes
- Themes repeated across centuries

Traditional reading:

```text
Genesis
 ↓
Exodus
 ↓
Leviticus
 ↓
...
 ↓
Revelation
```

Graph view:

```text
Numbers 21:9
     |
     | Typology
     v
John 3:14

Genesis 3
     |
     | Shared Theme
     v
Romans 5

Exodus 12
     |
     | Fulfillment
     v
1 Corinthians 5:7
```

---

# Why a Graph Instead of Hyperlinks?

Hyperlinks answer:

> What single document should I open next?

Graphs answer:

> What is connected to this idea?

For example:

Selecting "John 3:14" could reveal:

- Numbers 21:9
- John 12:32
- Galatians 3:13
- Revelation 22

with relationship labels explaining why those verses are connected.

---

---

# Example Graph Visualization

```text
                    Genesis 3
                         |
                  Shared Theme
                         |
                         v

Numbers 21:9 -----> John 3:14 -----> John 12:32
      |                |                 |
      |                |                 |
      |                v                 v
      |          Galatians 3:13    John 19:37
      |
      +---- Healing Symbol ----+
                               |
                               v
                        Revelation 22:2
```

---

# Knowledge Graph Model

## Nodes

Potential node types:

### Verses

```text
John 3:14
Genesis 3:15
Isaiah 53:5
```

### People

```text
Adam
Moses
David
Jesus
Paul
```

### Places

```text
Eden
Jerusalem
Bethlehem
Babylon
```

### Events

```text
The Exodus
The Flood
The Crucifixion
The Resurrection
```

### Themes

```text
Atonement
Covenant
Kingship
Sacrifice
Temple
```

### Symbols

```text
Lamb
Serpent
Tree of Life
Shepherd
Vine
```

---

# Relationship Types

## Direct Quote

The New Testament directly quotes the Old Testament.

Example:

```text
Isaiah → Matthew
```

---

## Allusion

Indirect reference recognizable to knowledgeable readers.

---

## Typology

Earlier figure or event foreshadows a later one.

Example:

```text
Bronze Serpent → Christ
Adam → Christ
```

---

## Fulfillment

Prophecy fulfilled later within Scripture.

---

## Shared Theme

Two passages discuss the same theological concept.

---

## Shared Symbol

Common imagery spanning multiple books.

---

## Covenant Connection

Passages linked by covenantal concepts.

---

## Parallel Event

Events that intentionally mirror each other.

---

# Example Relationships

## Bronze Serpent

```text
Numbers 21:9
      |
      | TYPOLOGY
      v
John 3:14
```

## Adam and Christ

```text
Genesis 3
      |
      | TYPOLOGY
      v
Romans 5
```

## Passover Lamb

```text
Exodus 12
      |
      | FULFILLMENT
      v
1 Corinthians 5:7
```

---

# MVP Database Design

## books

```sql
CREATE TABLE books (
    id INTEGER PRIMARY KEY,
    testament VARCHAR(10),
    name VARCHAR(50),
    abbreviation VARCHAR(10),
    position INTEGER
);
```

---

## verses

```sql
CREATE TABLE verses (
    id BIGINT PRIMARY KEY,
    book_id INTEGER NOT NULL,
    chapter INTEGER NOT NULL,
    verse INTEGER NOT NULL,
    text TEXT,

    FOREIGN KEY (book_id)
        REFERENCES books(id)
);
```

---

## relation_types

```sql
CREATE TABLE relation_types (
    code VARCHAR(50) PRIMARY KEY,
    description TEXT
);
```

Example values:

```text
DIRECT_QUOTE
ALLUSION
TYPOLOGY
FULFILLMENT
PARALLEL
SHARED_THEME
SHARED_SYMBOL
```

---

## relationships

```sql
CREATE TABLE relationships (
    id BIGINT PRIMARY KEY,

    source_verse_id BIGINT NOT NULL,
    target_verse_id BIGINT NOT NULL,

    relation_type VARCHAR(50) NOT NULL,

    confidence_score DECIMAL(3,2),
    notes TEXT
);
```

---

# Example JSON Structure

```json
{
  "verse": "John 3:14",
  "connections": [
    {
      "target": "Numbers 21:9",
      "type": "TYPOLOGY",
      "confidence": 0.95
    }
  ]
}
```

---

# Confidence and Evidence System

Not all biblical connections have the same certainty.

## Tier 1: Explicit

The text directly states the relationship.

## Tier 2: Strong Scholarly Consensus

Widely accepted but not explicitly stated.

## Tier 3: Interpretive

Tradition-dependent or debated.

Example:

```json
{
  "source": "John 3:14",
  "target": "Numbers 21:9",
  "relationship": "typology",
  "confidence": 0.95
}
```

---

# Visualization Example

```text
                    Genesis 3
                         |
                  Shared Theme
                         |
                         v

Numbers 21:9 -----> John 3:14 -----> John 12:32
      |                |                 |
      |                |                 |
      |                v                 v
      |          Galatians 3:13    John 19:37
      |
      +---- Healing Symbol ----+
                               |
                               v
                        Revelation 22:2
```

---

# Suggested Technology Stack

## Backend

- PostgreSQL
- Python (FastAPI)
- GraphQL or REST API

## Graph Storage (Future)

- Neo4j

## Frontend

- React
- TypeScript

## Visualization

- Cytoscape.js
- D3.js

---

# Example API Endpoints

## Verse Lookup

```http
GET /api/verses/john/3/14
```

## Related Verses

```http
GET /api/verses/john/3/14/connections
```

## Theme Search

```http
GET /api/themes/covenant
```

## Shortest Path Between Nodes

```http
GET /api/path/adam/jesus
```

---

# Future Features

## Interactive Scripture Map

Explore verses visually as connected nodes.

## Denominational Filters

Display only relationships accepted by:

- Anglican
- Catholic
- Orthodox
- Protestant
- Academic

## AI-Assisted Discovery

Use embeddings and semantic search to identify:

- Similar themes
- Related symbols
- Narrative parallels

## Learning Paths

Example:

```text
Tree of Life
    ↓
Eden
    ↓
Wisdom Literature
    ↓
Gospels
    ↓
Revelation
```

---

# Long-Range Vision

Move beyond verse-to-verse references.

```text
                     Messiah
                        |
      -----------------------------------
      |               |                 |
  Isaiah 53       Psalm 22         Daniel 7
      |               |                 |
      --------------- Jesus ------------
                        |
      -----------------------------------
      |               |                 |
    Cross      Resurrection        Kingship
```

The entire Bible becomes a navigable map of concepts.

---

# Sample Questions the System Could Answer

- Show every OT passage connected to the crucifixion.
- Trace the concept of covenant through Scripture.
- Show all appearances of the Tree of Life.
- Find all verses connected to sacrifice.
- Trace the theme of God's dwelling place.
- Display every messianic prophecy and fulfillment.

---

# Conclusion

A Biblical Knowledge Graph is more than a digital cross-reference system.

It transforms Scripture into an interconnected network of ideas, symbols, events, people, and themes.

The technology required is straightforward with modern databases and graph visualization tools. The greater challenge is scholarly curation, defining relationships, assigning confidence levels, and documenting supporting evidence.

The result would be an interactive map of biblical theology, making it possible to trace ideas across centuries of Scripture in ways that traditional books and footnotes cannot easily provide.
