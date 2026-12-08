# IntraShell Binary Format (ISBF) — Specification

## {0} 0. Conformance

ISBF readers and writers MUST accept all previous major versions of this
specification, and MUST reject any message declaring a future major version.
This policy prevents data corruption caused by reading documents whose wire
format the implementation does not understand.

## {1} 1. Overview

The IntraShell Binary Format (ISBF) is a self-describing, schema-driven,
block-level metaformat optimized for block allocation and concurrent I/O. It
is intended as the paging and framing layer on which developers can build
their own file formats, data stores, filesystems, and communication protocols
from first principles — without reinventing block framing, page recovery, or
endianness handling.

ISBF sits **below** database engines such as SQLite (which provide paging,
B-Trees, transactions, and query layers on top of a block layer) and **above**
encoding rules such as ASN.1 (which describe only field encoding, not block
layout or recovery). In this sense, ISBF is a *metaformat*: dialects define
structure and constraints over built-in data types, and `dialect` objects
(`0x0001`) themselves are ISBF structures.

A central design goal is **zero-copy accessibility**. Fixed slots and
fixed-width elements allow a parser to read any field's value directly from a
memory-mapped file — no deserialization, no intermediate copies, no offset
tables. On a little-endian machine, a `uint32` field at a known offset is
readable in place. This makes ISBF suitable for read-heavy workloads,
embedded systems with tight memory budgets, and any context where per-access
overhead matters.

Packed fields (`packed`) are the one exception: because their subfields share a
limb, extracting a subfield requires a mask-and-shift. Every other built-in
data type is directly readable in place (see Section 9.6 for details).

### {1.1} 1.1 Document structure

- Sections 2–5 define the terminology, limb model, field classes, ID pools,
  binary dialect/implementation layouts, and the ISTF textual grammar and
  examples.
- Section 6 defines the main binary message layout (header and data
  sections).
- Section 7 defines parser trace events, hard errors, and parseable errors.
- Section 8 defines security constraints and allocation bounds.
- Section 9 records design rationale, concurrency notes, storage primitives,
  and zero-copy guidance.

## {2} 2. Terminology

- **ISBF dialect**: a binary format defined using a `dialect` object
  (`0x0001`). A dialect specifies the structural types, field ordering, and
  constraints of the messages, objects, and fields that conform to it.
- **Message**: a single ISBF packet or file. It is the root container for the
  header and data sections.
- **Header**: the first section of an ISBF message. It carries the ISBF magic
  bytes, the ISBF version, the dialect magic bytes, and the dialect version.
- **Data**: the second section of an ISBF message. It carries a single main
  object (or a `dialect` object `0x0001` as the main object itself, or a
  `dialect` object `0x0001` as the first field of a main object).
- **Section**: a contiguous group of bytes within a message.
- **Schema**: the shape, field ordering, and constraints of a dialect or
  object.
- **Main object**: a top-level object declared with `main = true` in its
  dialect definition, acting as a message-layout rule. A dialect MUST declare
  at least one main object and MAY declare multiple main objects (for
  example, to represent distinct valid message layouts in a protocol). Only
  the last field of a main object may be an array that automatically becomes a
  flexible array.
- **Object**: a heterogeneous, ordered container of fields.
- **Field**: a single data element of a determined type.
- **Limb**: a 16-bit (2-byte) unit. Every field and size measurement is
  expressed in limbs. Limbs are the minimum addressable unit of an ISBF
  message.
- **Slot**: the fixed-size allocation (in limbs) for a field or container,
  declared in the dialect. Every non-flexible construct is fixed-size and
  zero-padded when unused.
- **Magic bytes**: four bytes identifying the ISBF format (`['I','S','B','F']`),
  or eight bytes identifying a dialect (derived from the dialect's name via
  truncated SHA-256).
- **ID**: a 16-bit unsigned number that identifies a construct or type within
  an ID pool.
- **Constant IDs**: reserved IDs shared across both the `Definition` and
  `Dialect` pools: `0x0000` (padding/skip), `0x0001` (`dialect` object),
  `0xFFFE` (write in progress), and `0xFFFF` (file termination).
- **`Definition` pool**: the built-in ID pool (`0x0002`–`0xFFFD`, plus
  constant IDs) containing the structural definition objects, comment object,
  and built-in constraint objects used inside a `dialect` object (`0x0001`)
  so the parser can read it and build a runtime `Dialect` pool.
- **`Dialect` pool**: the runtime ID pool (`0x0002`–`0xFFFD`, plus constant
  IDs) constructed from a dialect's definitions, holding the structural types
  and constraint objects defined for that dialect.
- **Metaformat**: a format for defining other formats. ISBF is a metaformat
  because `dialect` objects are themselves ISBF structures.
- **Trace event**: an informational parse event describing what the parser is
  doing. Trace events are not errors; they are emitted only when tracing is
  enabled.
- **Hard error**: a parse failure that prevents further parsing. The parser
  MUST stop immediately.
- **Parseable error**: a parse failure that permits continued parsing. The
  application may inspect the partially-parsed result, or may choose to abort.
- **Zero-copy access**: reading a field's value directly from the underlying
  buffer, without deserialization or copies.

## {3} 3. The Limb

A limb is the minimum addressable unit of the ISBF, and it's the structure that
wraps any information within a message. It is composed of 2 bytes or 16 bits,
and it's purpose is to enforce padding on the contained information without
major overhead.

In order to know how many limbs are needed to wrap any amount of bytes, it is
necessary to calculate the ceiling of the quotient of the amount of bytes
divided by 2, or `limbs = ceil(bytes / 2)`. In consequence, one can also
calculate how many bytes occupy a certain amount of limbs by multiplying them
by 2, or `bytes = limbs * 2`.

A single field may be composed of multiple limbs, and may also subdivide them to
hold individual pieces of the data that composes it, which will be called its
sections.

### {3.1} 3.1 Endianness

All limbs will be encoded in little-endian byte order unless they compose the
payload of a:

- Container data field `container` section (see [section 4.2.2][4.2.2]).
- Packed structural field subfield (see [section 5.1][5.1], item 11).

## {4} 4. Field classes

All fields within the ISBF are fixed size. In this sense, their binary layout
and the amount of limbs they occupy once a dialect is set doesn't change, no
matter how different end up being the information they will contain once
instanced as messages, it will always remain the same. In consequence, one could
also call any ISBF field as a slot, given that it is ignorant of whether the
contained information fully occupies it or not, it is simply a container of a
given size for it.

The fields supported by the ISBF can be classified based on their abstraction
level and variability of their size, for which the following classes are
derived:

### {4.1} 4.1 Marker fields

| **Section** |   ID  |
| :--------:  | :---: |
| **Limbs**   |   1   |

Marker fields are constants that the ISBF uses to signal specific sections or
states of the file, and they always occupy a single limb, which happens to be
their ID.

#### {4.1.1} 4.1.1 Padding

The padding marker is used to signal that there is no information in the section
of the message that is being read, and its ID is `0x0000`.

If the padding marker is found on the position of the ID of a structural
field, it means that the whole field is free and can be skipped while parsing,
or used when writing.

#### {4.1.2} 4.1.2 File termination

The file termination marker is used to signal the end of the file, no matter the
reported filesize by the operating system. Once found, parsing stops, and its
ID is `0xFFFF`.

#### {4.1.3} 4.1.3 Write in Progress (WIP)

The WIP marker is used to signal that the specific structural field is being
updated in the moment, and has as purpose to coordinate multiple writers and to
signal a potential message corruption in the case of a freshly opened message.
Its ID is `0xFFFE`.

### {4.2} 4.2 Data fields

Data fields contain the actual numerical, boolean, binary and textual data of
the message, and, depending on their structure, they can be subclassified in
atomic and container data classes.

#### {4.2.1} 4.2.1 Atomic data fields

| **Section** | Value |
| :--------:  | :---: |
| **Limbs**   | Fixed |

Atomic data fields contain numerical and boolean values, as their size is fixed
and every limb that composes them is used.

#### {4.2.2} 4.2.2 Container data fields

| **Section** |  Used Size | Container |
| :--------:  | :--------: | :-------: |
| **Limbs**   |      1     |    Fixed  |

Container data fields store BLOBs and text in a fixed amount of limbs, which
may not be fully used, so in order to know how many limbs of the container
section are actually used, a single used-size section contains an integer
with the amount of limbs of the container that are actually used, whose sign
indicates whether the last limb is fully used or only its first byte: positive
for a full limb, negative for half the limb.

### {4.3} 4.3 Structural fields

Structural fields contain other fields, may them be marker fields or data fields,
and they are the ones that will be used by the user to describe and use their own
dialects of the ISBF.

#### {4.3.1} 4.3.1 Objects

| **Section** |   ID   | Subfield N | Subfield N+M |
| :--------:  | :----: | :--------: | :----------: |
| **Limbs**   |    1   |    Fixed   |     Fixed    |

Objects contain both data fields and structural fields within them as their
subfields, and are the basic instanceable unit by a dialect. The amount of
subfields they can contain is limited to 10, so in order to expand beyond this
limit, nesting objects is necessary.

Each subfield may vary in size and structure at the definition of the object,
but their ordering remains constant in the object, and the sum of its sizes
plus 1 becomes the total object size, which can be expressed as
`limbs = 1 + sum(subfields)`.

#### {4.3.2} 4.3.2 Variants

| **Section** |    Object A, B or C  |
| :--------:  | :------------------: |
| **Limbs**   |         Fixed        |

A variant is used inside a dialect definition to allow a selection of potential
objects to occupy a given slot. In order to do this, it calculates the size
of every allowed object and selects the biggest as its own size, so it can fit
any of the smaller ones without problems, while also allowing the biggest to
be used.

In practice, a variant is simply a way to create a generic slot that can fit any
of the possible cases, which are limited to 10. In order to extend the list of
supported objects, a variant can include in their list another variant, so the
size of the children becomes one of the sizes to compare against its siblings.
This also means that its size can be written as the result of the following
expression: `limbs = max(object size A, object size B, object size C)` or, in
the case of nested variants:
`limbs = max(variant size A, object size B, variant size C)`.

#### {4.3.3} 4.3.3 Arrays

| **Section** |   ID   |   Size   |    Objects or Variants    |
| :--------:  | :----: | :------: | :-----------------------: |
|  **Limbs**  |    1   |     2    | Element size * array size |

Arrays serve as a way to contain multiple elements of the same type inside a
single slot, by creating a slot big enough to contain the specified number of
instances and subdividing it to place one after the other. For a fixed-size
array, the allocated size is `limbs = 3 + (element size * array size)` when
instanced in a message, and its full capacity is allocated upfront.

All arrays are fixed size **except** an array declared as the **last field**
of a `main = true` object, which is automatically converted to a **flexible
array**. While a fixed-size array has its full size allocated upfront, a
flexible array grows and shrinks dynamically with the file.

Given that arrays use 2 limbs to hold the integer for the number of elements
they contain, they are able to hold a total of 2^31^ elements inside them
(`int32`). Supporting a certain amount of elements doesn't mean that all of
them will be instanced, so the specified size marks how many elements are
instanced within the slots, in a sequential manner.

## {5} 5. ID pools and dialects

Fields of any class need to be identified by an ID which is set in the dialect
definition, but if multiple dialects were to coexist with their IDs inside the
same collection of IDs, collision would be inevitable, so ID pools are employed:
dedicated structures to keep the IDs associated to a certain dialect separated
from each other.

Pools may be built with any data structure that allows to separate the IDs of
each dialect so both can have the same without collision, but one way to model
them is to have a hash table of dialect magic bytes, whose value is the
reference to another hash table with its IDs and their semantic trees.

### {5.1} 5.1. The dialect object and definition pool

To declare a new dialect of the ISBF, a `dialect` object is used, which is
defined by the built-in `Definition` dialect. As the dialect is not defined in a
separate file, but instead is built-in in the parser, this one must hardcode
the parsing routines based on the following layouts and descriptions (hex
ranges in the tables below illustrate raw wire/hex representation values):

1. **`dialect` object layout**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0001        | Dialect's object ID                    |
| 1        | 1        | variable      | "Used Size" section of name container  |
| 2        | 128      | variable      | UTF-8 string with the dialect's name   |
| 130      | 1        | variable      | Major version of the dialect           |
| 131      | 1        | 0x0002        | Definitions array's ID                 |
| 132      | variable | variable      | Definition variant instances           |

2. **`definitions array` layout**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0002        | Definitions array's ID                 |
| 1        | 2        | variable      | Definitions array's current size       |
| 3        | variable | variable      | `definition` (0x0003) instances        |

3. **`definition` (0x0003) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x0004   | Variant      | Atomic data field definitions                      |
| 0x0005   | Variant      | Container data field definitions                   |
| 0x0006   | Variant      | Structure field definitions                        |

4. **`atomic data field definitions` (0x0004) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x0007   | Object       | Boolean                                            |
| 0x0008   | Variant      | Signed integers                                    |
| 0x0009   | Variant      | Unsigned integers                                  |
| 0x000A   | Variant      | Floating point numbers                             |
| 0x000B   | Object       | Packed limb                                        |

5. **`container data field definitions` (0x0005) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x000C   | Variant      | Arbitrary length numbers                           |
| 0x000D   | Object       | BLOB                                               |
| 0x000E   | Object       | UTF-8                                              |

6. **`structure field definition` (0x0006) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x000F   | Object       | `object`                                           |
| 0x0010   | Object       | `comment`                                          |
| 0x0011   | Object       | `variant`                                          |
| 0x0012   | Object       | `array`                                            |

7. **`boolean` (0x0007) value (atomic)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0007        | Boolean value ID                       |

8. **`signed integers` (0x0008) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x000C   | Object       | `int8`                                             |
| 0x000D   | Object       | `int16`                                            |
| 0x000E   | Object       | `int32`                                            |
| 0x000F   | Object       | `int64`                                            |

9. **`unsigned integers` (0x0009) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x0010   | Object       | `uint8`                                            |
| 0x0011   | Object       | `uint16`                                           |
| 0x0012   | Object       | `uint32`                                           |
| 0x0013   | Object       | `uint64`                                           |

10. **`floating point numbers` (0x000A) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x0014   | Object       | `float32`                                          |
| 0x0015   | Object       | `float64`                                          |

11. **`packed limb` (0x000B) Definition (object)**:

| **Limb** | **Size** | **Hex Value**  |            **Semantic Value**         |
| :------: | :------: | :------------: | :------------------------------------ |
| 0        | 1        | 0x000B         | Packed limb definition ID             |
| 1        | 1        | variable       | Packed limb dialect ID                |
| 2        | 1        | 0x0000 - 0x0003| First half subdivision                |
| 3        | 1        | 0x0000 - 0x0003| Second half subdivision               |

> A packed limb is essentially a precomputed bitfield where a limb is split
> in two halves, and said halves are split depending on the selected case:
>
> 0. A full byte
> 1. 2 nibbles
> 2. 1 nibble and 4 bits
> 3. 8 bits
>
> The biggest bitfield is placed before the smallest, in a LSB to MSB manner.
> **The bitfields are little-endian encoded.**

12. **`arbitrary length numbers` (0x000C) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x0013   | Object       | `natural`                                          |
| 0x0014   | Object       | `integer`                                          |

13. **`blob` container definition (0x000D)**:

| **Limb** | **Size** | **Hex Value**        |      **Semantic Value**         |
| :------: | :------: | :------------------: | :------------------------------ |
| 0        | 1        | 0x000D               | BLOB definition ID              |
| 1        | 1        | variable             | BLOB dialect ID                 |
| 2        | 1        | variable             | Size of the payload in limbs    |
| 3        | 1        | variable             | Minimum size of the payload     |
| 4        | 1        | variable             | Divisor of the size             |
| 5        | 1        | 0x0000 - 0x0002      | Parity of the size              |

14. **`utf-8 string` container definition (0x000E)**:

| **Limb** | **Size** | **Hex Value**        |        **Semantic Value**       |
| :------: | :------: | :------------------: | :-----------------------------: |
| 0        | 1        | 0x000E               | UTF-8 string definition ID      |
| 1        | 1        | variable             | UTF-8 string dialect ID         |
| 2        | 1        | variable             | Size of the payload in limbs    |
| 3        | 1        | variable             | Minimum size of the payload     |
| 4        | 1        | variable             | Divisor of the size             |
| 5        | 1        | 0x0000 - 0x0002      | Parity of the size              |
| 6        | 1        | 0x0016               | Array of allowed UTF-8 ranges ID|
| 7        | 2        | variable             | Used size of the array          |
| 9        | 40       | variable             | Ranges (10 pairs of `uint32`)   |

15. **`object` structure definition (0x000F)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x000F          | Object definition ID                 |
| 1        | 1        | variable        | Object dialect ID                    |
| 2        | 1        | 0x0017          | Array of fields (dialect IDs)        |
| 3        | 2        | variable        | Used size of the array               |
| 5        | 10       | variable        | Dialects IDs (10 ID limbs)           |
| 15       | 1        | 0x0000 - 0x0001 | Is main flag (0: false, 1: true)     |

16. **`comment` structure declaration (0x0010)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0010        | Comment definition ID                  |
| 1        | 1        | variable      | Comment dialect ID                     |
| 2        | 1        | variable      | Dialect ID that is being commented     |
| 3        | 1        | variable      | Comment number (used for ordering)     |
| 4        | 1        | variable      | "Used Size" of the string container    |
| 5        | 128      | variable      | UTF-8 string payload                   |

> Use comment dialect ID `0x0001` for commenting the dialect.

> Use comment number `0` for naming the specific dialect ID.

17. **`variant` structure definition (0x0011)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0011        | Variant definition ID                  |
| 1        | 1        | variable      | Variant dialect ID                     |
| 2        | 1        | 0x0018        | Array of dialect IDs (objects/variants)|
| 3        | 2        | variable      | "Used Size" of the array               |
| 5        | 10       | variable      | Dialect IDs (10 limbs)                 |

18. **`array` structure definition (0x0012)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0012        | Array definition ID                    |
| 1        | 1        | variable      | Array dialect ID                       |
| 2        | 1        | variable      | Array type (object/variant dialect ID) |
| 3        | 2        | variable      | Array size                             |

19. **`natural` container definition (0x0013)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0013        | Natural definition ID                  |
| 1        | 1        | variable      | Natural dialect ID                     |
| 2        | 1        | variable      | Natural size in 4 limb increments      |

20. **`integer` container definition (0x0014)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0014        | Integer definition ID                  |
| 1        | 1        | variable      | Integer dialect ID                     |
| 2        | 1        | variable      | Integer size in 4 limb increments      |

> Integers add 1 to their limb count given that they use a single limb before
> the actual number to tell whether it is positive (`0`) or negative (`1`).

21. **`int8` definition (0x000C)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x000C          | `int8` definition ID                 |
| 1        | 1        | 0x0000 - 0x00FF | Minimum value (hex representation)   |
| 2        | 1        | 0x0000 - 0x00FF | Maximum value (hex representation)   |
| 3        | 1        | 0x0000 - 0x0002 | Parity                               |
| 4        | 1        | 0x0000 - 0x00FF | Divisor (hex representation)         |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

22. **`int16` definition (0x000D)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x000D          | `int16` definition ID                |
| 1        | 1        | 0x0000 - 0xFFFF | Minimum value (hex representation)   |
| 2        | 1        | 0x0000 - 0xFFFF | Maximum value (hex representation)   |
| 3        | 1        | 0x0000 - 0x0002 | Parity                               |
| 4        | 1        | 0x0000 - 0xFFFF | Divisor (hex representation)         |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

23. **`int32` definition (0x000E)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x000E          | `int32` definition ID                |
| 1        | 2        | 0 - 2^32^       | Minimum value (hex representation)   |
| 3        | 2        | 0 - 2^32^       | Maximum value (hex representation)   |
| 5        | 1        | 0x0000 - 0x0002 | Parity                               |
| 6        | 2        | 0 - 2^32^       | Divisor (hex representation)         |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

24. **`int64` definition (0x000F)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x000F          | `int64` definition ID                |
| 1        | 4        | 0 - 2^64^       | Minimum value (hex representation)   |
| 5        | 4        | 0 - 2^64^       | Maximum value (hex representation)   |
| 9        | 1        | 0x0000 - 0x0002 | Parity                               |
| 10       | 4        | 0 - 2^64^       | Divisor (hex representation)         |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

25. **`uint8` definition (0x0010)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x0010          | `uint8` definition ID                 |
| 1        | 1        | 0x0000 - 0x00FF | Minimum value                        |
| 2        | 1        | 0x0000 - 0x00FF | Maximum value                        |
| 3        | 1        | 0x0000 - 0x0002 | Parity                               |
| 4        | 1        | 0x0000 - 0x00FF | Divisor                              |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

26. **`uint16` definition (0x0011)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x0011          | `uint16` definition ID                |
| 1        | 1        | 0x0000 - 0xFFFF | Minimum value                        |
| 2        | 1        | 0x0000 - 0xFFFF | Maximum value                        |
| 3        | 1        | 0x0000 - 0x0002 | Parity                               |
| 4        | 1        | 0x0000 - 0xFFFF | Divisor                              |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

27. **`uint32` definition (0x0012)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x0012          | `uint32` definition ID                |
| 1        | 4        | 0 - 2^32^       | Minimum value                        |
| 5        | 4        | 0 - 2^32^       | Maximum value                        |
| 9        | 1        | 0x0000 - 0x0002 | Parity                               |
| 10       | 4        | 0 - 2^32^       | Divisor                              |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

28. **`uint64` definition (0x0013)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x0013          | `uint64` definition ID                |
| 1        | 4        | 0 - 2^64^       | Minimum value                        |
| 5        | 4        | 0 - 2^64^       | Maximum value                        |
| 9        | 1        | 0x0000 - 0x0002 | Parity                               |
| 10       | 4        | 0 - 2^64^       | Divisor                              |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

29. **`float32` definition (0x0014)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x0014          | `float32` definition ID              |
| 1        | 2        | 0 - 2^32^       | Minimum value (hex representation)   |
| 3        | 2        | 0 - 2^32^       | Maximum value (hex representation)   |
| 5        | 1        | 0x0000 - 0x0002 | Parity                               |
| 6        | 2        | 0 - 2^32^       | Divisor (hex representation)         |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

30. **`float64` definition (0x0015)**:

| **Limb** | **Size** | **Hex Value**   |            **Semantic Value**        |
| :------: | :------: | :-----------:   | :----------------------------------- |
| 0        | 1        | 0x0015          | `float64` definition ID              |
| 1        | 4        | 0 - 2^64^       | Minimum value (hex representation)   |
| 5        | 4        | 0 - 2^64^       | Maximum value (hex representation)   |
| 9        | 1        | 0x0000 - 0x0002 | Parity                               |
| 10       | 4        | 0 - 2^64^       | Divisor (hex representation)         |

> Parity:
>
> 0. Doesn't matter
> 1. Odd
> 2. Pair

### {5.2} 5.2. Binary structure of a dialect implementation

1. **`boolean` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 1        | 0x0000 - 0x0001 | Boolean value (`0` false, `1` true)  |

2. **`blob` implementation**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | variable      | Size of the BLOB                       |
| 1        | variable | variable      | BLOB payload                           |

3. **`utf-8 string` implementation**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | variable      | Size of the UTF-8 string               |
| 1        | variable | variable      | UTF-8 string payload                   |

4. **`object` implementation**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | variable      | Object dialect ID                      |
| 1        | variable | variable      | Object's fields                        |

5. **`variant` implementation**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | variable      | Allowed dialect ID                     |

6. **`array` implementation**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | variable      | Array dialect ID                       |
| 1        | 2        | variable      | Array used size                        |
| 3        | variable | variable      | Array slots                            |

7. **`natural` implementation**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | variable      | Size of the `natural` container        |
| 1        | variable | variable      | Natural number                         |

8. **`integer` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 1        | variable        | Size of the `integer` container      |
| 1        | 1        | 0x0000 - 0x0001 | Sign of the integer number           |
| 2        | variable | variable        | Integer number                       |

9. **`int8` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 1        | variable        | `int8` value                         |

10. **`int16` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 1        | variable        | `int16` value                        |

11. **`int32` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 2        | variable        | `int32` value                        |

12. **`int64` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 4        | variable        | `int64` value                        |

13. **`uint8` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 1        | variable        | `uint8` value                        |

14. **`uint16` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 1        | variable        | `uint16` value                       |

15. **`uint32` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 2        | variable        | `uint32` value                       |

16. **`uint64` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 4        | variable        | `uint64` value                       |

17. **`float32` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 2        | variable        | `float32` value                      |

18. **`float64` implementation**:

| **Limb** | **Size** |  **Hex Value**  |            **Semantic Value**        |
| :------: | :------: | :-------------: | :----------------------------------- |
| 0        | 4        | variable        | `float64` value                      |

## {5.3} 5.3. Textual representation (ISTF)

To textually represent an ISBF dialect, a domain specific language called
IntraShell Textual Format (ISTF) is used, which implements a line-oriented
grammar with newlines as line terminators and whitespaces as a nesting flag.
It is designed to support lazy evaluation and have its full syntax tree built
in a single line reading loop.

`#` and `#[...]#` comments are ignored by the parser and have no effect on its
output, whereas `comment` schema definitions are emitted into the binary
dialect file.

```ebnf
(* --- Whitespace, Lines & Trivia ------------------------------------------ *)
newline       = "\n" ;
space         = " " ;
whitespaces   = { space } ;
indent        = { space } ; (* Checked against indent stack in line loop; must be 0 for definitions *)
anyChar       = ? any character except newline ? ;

(* Ignored by parser; no effect on output *)
comment_line  = indent, ( ("#", { anyChar }) | ("#[", { anyChar | newline }, "]#") ), newline ;
blank_line    = indent, newline ;

(* --- Lexical Atoms ------------------------------------------------------- *)
digit         = "0".."9" ;
hexChar       = digit | "A".."F" | "a".."f" ;
letter        = "A".."Z" | "a".."z" ;
ident         = letter, { letter | digit | "_" } ;

unsigned_int  = digit, { digit } ;
hex_bytes     = "x", hexChar, hexChar, { "x", hexChar, hexChar } ;
hex_num       = "0x", hexChar, { hexChar } | hex_bytes ;
number        = [ "-" | "+" ], ( unsigned_int, [ ".", unsigned_int ] | hex_num ) ;
string        = '"', { ( anyChar - '"' ) | '\"' }, '"' ;
boolean       = "true" | "false" ;
literal       = boolean | number | string ;

(* --- Line Forms ---------------------------------------------------------- *)
(* References an existing dialect by name, numeric ID, or hex ID/bytes *)
import_line   = indent, "import", space, whitespaces, ( string | unsigned_int | hex_num ), newline ;

(* Declares the dialect header line (e.g., dialect "MyDialect"); must be top-level (indent = 0) *)
dia_head      = indent, "dialect", space, whitespaces, string, newline ;

(* Declares a schema definition (e.g., object 2 "node"); must be top-level (indent = 0) *)
def_head      = indent, ident, space, whitespaces, ( unsigned_int | hex_num ), [ space, whitespaces, string ], newline ;

(* Assigns a literal value or opens a multiline list inside a definition block *)
prop_line     = indent, ident, whitespaces, "=", whitespaces, ( literal | "[" ), newline ;

(* Closes an open multiline list ("[ ... ]") *)
list_end      = indent, "]", newline ;

(* Starts a root or nested message instance by ID or name *)
inst_head     = indent, ( unsigned_int | hex_num | string ), newline ;

(* Supplies a literal element/field value or opens a nested multiline list *)
value_line    = indent, ( literal | "[" ), newline ;

line          = blank_line
              | comment_line
              | import_line
              | dia_head
              | def_head
              | prop_line
              | list_end
              | inst_head
              | value_line ;

file          = { line } ;

(*
Supported schema classes and their properties (validated semantically against binary layout):
- dialect
  - version: uint16
- packed
  - fh: uint8 (first half: 0 - 3)
  - sh: uint8 (second half: 0 - 3)
- boolean
- int8
  - min: int8
  - max: int8
  - parity: uint8 (0 - 2)
  - divisor: int8
- int16
  - min: int16
  - max: int16
  - parity: uint8 (0 - 2)
  - divisor: int16
- int32
  - min: int32
  - max: int32
  - parity: uint8 (0 - 2)
  - divisor: int32
- int64
  - min: int64
  - max: int64
  - parity: uint8 (0 - 2)
  - divisor: int64
- uint8
  - min: uint8
  - max: uint8
  - parity: uint8 (0 - 2)
  - divisor: uint8
- uint16
  - min: uint16
  - max: uint16
  - parity: uint8 (0 - 2)
  - divisor: uint16
- uint32
  - min: uint32
  - max: uint32
  - parity: uint8 (0 - 2)
  - divisor: uint32
- uint64
  - min: uint64
  - max: uint64
  - parity: uint8 (0 - 2)
  - divisor: uint64
- float32
  - min: float32
  - max: float32
  - parity: uint8 (0 - 2)
  - divisor: float32
- float64
  - min: float64
  - max: float64
  - parity: uint8 (0 - 2)
  - divisor: float64
- natural
  - size: uint16
- integer
  - size: uint16
- blob
  - size: uint16
  - minSize: uint16
  - divisor: uint16
  - parity: uint8 (0 - 2)
- string
  - size: uint16
  - minSize: uint16
  - divisor: uint16
  - parity: uint8 (0 - 2)
  - allowedRanges: array[10, array[2, uint32]]
- object
  - main: boolean
  - fields: array[10, uint16]
- array
  - type: uint16
  - size: uint32
- variant
  - allowedIds: array[10, uint16]
- comment
  - target: uint16
  - number: uint16
  - text: string (up to 128 bytes)
*)
```

### {5.3.1} 5.3.1. Examples of the grammar

- **Definition and implementation**:

```istf
dialect "Contacts"
  version = 1

string 3 "name"
  size = 256
  allowedRanges = [
    [
      65
      90
    ]
    [
      97
      122
    ]
    [
      32
    ]
  ]
string 5 "Country code"
  size = 3
  minSize = 2
  allowedRanges = [
    [
      43
    ]
    [
      48
      57
    ]
  ]
string 6 "number"
  size = 10
  minSize = 10
  allowedRanges = [
    [
      48
      57
    ]
  ]
object 4 "phone"
  fields = [
    5
    6
  ]
object 2 "person"
  fields = [
    3
    4
  ]
array 8 "people"
  type = 2
  size = 10
object 7 "addressBook"
  main = true
  fields = [
    8
  ]

7
  [
    "person"
      "some name"
      "phone"
        "+58"
        "1234567890"
    "person"
      "other name"
      "phone"
        "+57"
        "1234567890"
  ]
```

- **Implementation**:

```istf
import "Contacts"

7
  [
    "person"
      "some name"
      "phone"
        "+58"
        "1234567890"
    "person"
      "other name"
      "phone"
        "+57"
        "1234567890"
  ]
```

- **Definition**:

```istf
dialect "Contacts"
  version = 1

string 3 "name"
  size = 256
  allowedRanges = [
    [
      65
      90
    ]
    [
      97
      122
    ]
    [
      32
    ]
  ]
string 5 "Country code"
  size = 3
  minSize = 2
  allowedRanges = [
    [
      43
    ]
    [
      48
      57
    ]
  ]
string 6 "number"
  size = 10
  minSize = 10
  allowedRanges = [
    [
      48
      57
    ]
  ]
object 4 "phone"
  fields = [
    5
    6
  ]
object 2 "person"
  fields = [
    3
    4
  ]
array 8 "people"
  type = 2
  size = 10
object 7 "addressBook"
  main = true
  fields = [
    8
  ]
```

## {6} 6. Main binary structure

| **Section**       | Header |   Data   |
| ----------------- | ------ | -------- |
| **Size in bytes** |   16   | variable |

An ISBF message is divided into:

1. **Header**: the magic bytes and version for both the ISBF format and the
   dialect.
2. **Data**: the payload.

### {6.1} 6.1 Header section

| **Field**         | Magic bytes | Version | Dialect's MB | Dialect's version |
| ----------------- | ----------- | ------- | ------------ | ----------------- |
| **Size in bytes** |      4      |    2    |       8      |         2         |

- **Magic bytes**: `['I','S','B','F']`.
- **Version**: a `uint16` carrying the major version of the ISBF specification.
- **Dialect's magic bytes**: the eight bytes derived from the dialect's name
  as declared in its `dialect` object. Derivation: encode the name as UTF-8,
  hash with SHA-256, take the first 8 bytes of the digest.
- **Dialect's version**: a `uint16` carrying the major version of the dialect.

The header identifies which dialect is being read. When a message's main
object is a `dialect` object (`0x0001`), that message provides the dialect
definition for the dialect identified by the header.

#### {6.1.1} 6.1.1 Interpreting the magic bytes

The 4-byte magic byte sequence `['I','S','B','F']`, interpreted as a
little-endian `uint32`, has the value `0x46425349`. This value doubles as an
endianness sanity check: a big-endian reader interpreting the same bytes as a
`uint32` would obtain `0x49534246`, which does not match. ISBF mandates that
readers detect this mismatch and reject the message as an endianness
violation.

### {6.2} 6.2 Data section

The data section consists of a single main object or a `dialect` object
(`0x0001`) acting as the main object itself.

A `dialect` object (`0x0001`) may appear in **only two places**:

1. **As the main object itself** at the start of the data section (limb 0 of
   the data section is `0x0001`), defining the dialect.
2. **As the first field of a main object** (and in no other position: never
   nested later in an object, never inside an array, never inside a
   sub-object, and never inside a variant). In this case, the main object's
   own ID limb is at limb 0 of the data section, and the `dialect` object
   (`0x0001`) begins at limb 1 (the second limb of the data section).

Because of this placement rule, if a `dialect` object is present in a
message, its ID (`0x0001`) is guaranteed to appear in either the **first** or
**second** limb of the data section and can be read directly from there.


## {7} 7. Error handling and trace events

The parser reports its state through 8-bit codes across four categories:

- **Success (`0x01`)**: clean parse completion.
- **Trace events (`0x02`–`0x24` subset)**: informational events emitted only
  when tracing is enabled; never returned as errors.
- **Hard errors**: parse failures that prevent further parsing; parser MUST
  stop immediately and return the code.
- **Parseable errors**: parse failures that permit continued parsing; caller
  may inspect partial results and decide whether to abort, log, or recover.

### {7.1} 7.1. Success

| Code   | Name | Category |
| ------ | ---- | -------- |
| `0x01` | Ok   | Success  |

### {7.2} 7.2. Trace events

| Code   | Name                                | Category |
| ------ | ----------------------------------- | -------- |
| `0x02` | Found header                        | Trace    |
| `0x04` | Supported ISBF version found        | Trace    |
| `0x07` | Found embedded dialect              | Trace    |
| `0x0A` | Dialect valid                       | Trace    |
| `0x0C` | Found atomic field                  | Trace    |
| `0x0D` | Atomic field's value is valid       | Trace    |
| `0x0F` | Found container field               | Trace    |
| `0x10` | Container field's size is valid     | Trace    |
| `0x12` | Found packed field                  | Trace    |
| `0x16` | Found object field                  | Trace    |
| `0x17` | Found variant field                 | Trace    |
| `0x18` | Variant field's value/ID is valid   | Trace    |
| `0x1A` | Found array field                   | Trace    |
| `0x1B` | Array field's size is valid         | Trace    |
| `0x1D` | Found padding/skip field            | Trace    |
| `0x1F` | Found file termination field        | Trace    |

### {7.3} 7.3. Hard errors

| Code   | Name                                | Category |
| ------ | ----------------------------------- | -------- |
| `0x03` | Header not found                    | Hard     |
| `0x05` | Unsupported ISBF version found      | Hard     |
| `0x08` | Invalid embedded dialect            | Hard     |
| `0x09` | Dialect beyond size constraint      | Hard     |
| `0x0B` | Dialect invalid                     | Hard     |
| `0x24` | File is beyond the size constraint  | Hard     |
| `0x25` | Allocation budget exceeded          | Hard     |
| `0x26` | Header and dialect don't match      | Hard     |

### {7.4} 7.4. Parseable errors

| Code   | Name                               | Category  |
| ------ | ---------------------------------- | --------- |
| `0x06` | Unrecognized dialect's MB          | Parseable |
| `0x0E` | Atomic field's value is invalid    | Parseable |
| `0x11` | Container field's size is invalid  | Parseable |
| `0x15` | Packed field's value is invalid    | Parseable |
| `0x19` | Variant field's value/ID is invalid| Parseable |
| `0x1C` | Array field's size is invalid      | Parseable |
| `0x1E` | Found padding/skip at an ID limb   | Parseable |
| `0x20` | Found file termination prematurely | Parseable |
| `0x21` | Found WIP field                    | Parseable |
| `0x22` | Unrecognized ID                    | Parseable |
| `0x23` | Couldn't allocate more space       | Parseable |

### {7.5} 7.5. Numbering stability

Error code assignments are stable across revisions. New codes may be added at
`0x27` and above; existing codes will not be reassigned. Implementations may
add implementation-specific diagnostic codes at `0x80` and above if clearly
documented.

## {8} 8. Security

### {8.1} 8.1. Integer overflow in field size

A parser MUST reject messages in which any field's `Size` section exceeds the
bounds of the field, emitting `0x11` for containers and `0x1C` for arrays.

### {8.2} 8.2. Recursive object definitions

A parser MUST reject dialect definitions with cyclic/self-referential nesting
at the same taxonomical level, emitting `0x08` for embedded `dialect` objects
(`0x0001`) and `0x0B` for standalone/pre-shared dialect definitions.

### {8.3} 8.3. Header and dialect mismatch

When reading a `dialect` object (`0x0001`), a parser MUST derive the magic
bytes from the dialect's 128-limb name field (first 8 bytes of SHA-256) and
compare both the derived magic bytes and the dialect version against the
header's Dialect MB and Dialect version. If either does not match, the parser
MUST stop immediately and emit hard error `0x26` (*Header and dialect don't
match*).

### {8.4} 8.4. Dialect magic byte collision

Because dialect magic bytes are derived by truncating SHA-256 to 8 bytes,
parsers MUST support:
- Opening with a pre-shared dialect and ignoring embedded `dialect` objects
  (default).
- Opening and parsing with an embedded `dialect` object (when present in
  limb 0 or limb 1 of the data section).
- Opening and ignoring dialect definitions (inspection mode).

### {8.5} 8.5. Embedded dialect size limit

Parsers MUST accept a per-call size limit (default **32 KB**) for reading a
`dialect` object (`0x0001`) before parsing it, rejecting oversized
definitions with hard error `0x09`.

### {8.6} 8.6. Fixed-size array allocation bounds

Parsers MUST accept a per-call **allocation budget** (defaulting to the
embedded-dialect limit, 32 KB) and perform a pre-flight size check across
object slots, fixed-size arrays, and variants before allocating or traversing
memory, returning `0x25` if exceeded.

### {8.7} 8.7. File termination inside variants

`0xFFFF` MUST NOT appear as an allowed variant alternative or active variant
ID limb; if encountered within a variant field, the parser MUST emit `0x20`.

## {9} 9. Notes

### {9.1} 9.1. Versioning of ISBF and its dialects

Versions use `Major.Revision`, where `Major` identifies the format/dialect
revision enforced by parsers and `Revision` tracks specification document
revisions.

### {9.2} 9.2. Design rationale

ISBF acts as a block-level metaformat substrate—below databases like SQLite
(no B-trees, query planner, or built-in WAL) and above pure field encoders
like ASN.1—so developers can build data stores, filesystems, and protocols on
a shared limb-aligned foundation.

### {9.3} 9.3. Bootstrapping the `Definition` pool

The parser hard-codes the `Definition` pool rules (`0x0002`–`0x0018`),
constant IDs (`0x0000`, `0x0001`, `0xFFFE`, `0xFFFF`), and `0x0001` `dialect`
object layout so it can read any `dialect` object, construct the runtime
`Dialect` pool, and parse messages for that dialect.

### {9.4} 9.4. Concurrency

Because `0xFFFE` (WIP) in memory/storage is not nanosecond-atomic across
threads/processes, parsers/writers should pair WIP markers with a lock-free
tracking structure (such as a lock-free circular list of in-flight slots) and
enforce sequential appends with a lock.

### {9.5} 9.5. ACID and Storage Engine Primitives

ISBF provides the foundational primitives for storage engines, but
deliberately delegates higher-level algorithms to the developer building the
dialect and system on top of it. Specifically:

- **Write-Ahead Logging (WAL) & Transactions:** ISBF provides the WIP
  slot-level atomic primitive. Multi-slot transactions and WAL staging
  buffers must be implemented by the developer. The ISBF layout enables this
  by allowing developers to store a WAL in a flexible array or an isolated
  file block.
- **Paging:** Paging is natively supported via flexible arrays. A dialect can
  declare a flexible array of 4KB (or 8KB/16KB) container elements. The
  developer manages the mapping of logical pages to these array indices.
- **MVCC (Multi-Version Concurrency Control):** Arrays carry ID limbs for
  every element. Combined with WIP markers, this enables developers to
  implement MVCC by tracking element versions and locking specific array
  slots without affecting other elements.
- **Free Space Management & Allocators:** The `0x0000` (Padding/Skip) marker
  acts as the primitive for unallocated or free space. The developer is
  responsible for implementing the actual allocator (e.g., a free-list, a
  bitmap, or an extent tree) that tracks these padding slots.
- **Extent Coalescence:** When freeing adjacent blocks, the developer's
  allocator should coalesce adjacent `0x0000` padding slots into larger
  extents to prevent fragmentation.
- **Sparse Files & Hole Punching:** Because the parser relies on
  dialect-inferred offsets and the `0xFFFF` terminator rather than the
  OS-reported file size, developers can natively use OS-level sparse file
  allocation. Empty spaces containing `0x0000` do not need to be physically
  written to the disk.

### {9.6} 9.6. Zero-copy design

Fixed slots, 16-bit limb alignment, little-endian layout, and single-limb
used-size prefixes on containers enable direct pointer/slice reads without
deserialization. Packed fields require bit-masking and shifting to extract
subfields, and a flexible array declared as the last field of a `main = true`
object can shift offsets as the file grows or shrinks, so callers holding
references across mutations should re-resolve after writes.

[0]: #0
[1]: #1
[1.1]: #1.1
[2]: #2
[3]: #3
[3.1]: #3.1
[4]: #4
[4.1]: #4.1
[4.1.1]: #4.1.1
[4.1.2]: #4.1.2
[4.1.3]: #4.1.3
[4.2]: #4.2
[4.2.1]: #4.2.1
[4.2.2]: #4.2.2
[4.3]: #4.3
[4.3.1]: #4.3.1
[4.3.2]: #4.3.2
[4.3.3]: #4.3.3
[5]: #5
[5.1]: #5.1
[5.2]: #5.2
[5.3]: #5.3
[5.3.1]: #5.3.1
[6]: #6
[6.1]: #6.1
[6.1.1]: #6.1.1
[6.2]: #6.2
[7]: #7
[7.1]: #7.1
[7.2]: #7.2
[7.3]: #7.3
[7.4]: #7.4
[7.5]: #7.5
[8]: #8
[8.1]: #8.1
[8.2]: #8.2
[8.3]: #8.3
[8.4]: #8.4
[8.5]: #8.5
[8.6]: #8.6
[8.7]: #8.7
[9]: #9
[9.1]: #9.1
[9.2]: #9.2
[9.3]: #9.3
[9.4]: #9.4
[9.5]: #9.5
[9.6]: #9.6
