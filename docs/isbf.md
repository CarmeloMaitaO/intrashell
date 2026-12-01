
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

Bitfields are the one exception: because their subfields share a limb,
extracting a subfield requires a mask-and-shift. Every other built-in data
type is directly readable in place (see Section 10.6 for details).

### {1.1} 1.1 Document structure

- Sections 2–5 define the wire format, three-tier class model, ID pools, and
  constant IDs common to all ISBF messages.
- Section 6 defines the `Definition` pool (the built-in schema pool used to
  read a `dialect` object and construct a runtime `Dialect` pool).
- Section 7 defines the structure of the `dialect` object (`0x0001`) and
  provides a worked example.
- Sections 8–9 define error handling and security considerations.
- Section 10 records design rationale and scope notes.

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
- **Main object**: a top-level object declared with `is_main = true` in its
  dialect definition, acting as a message-layout rule. A dialect MUST declare
  at least one main object and MAY declare multiple main objects (for
  example, to represent distinct valid message layouts in a protocol). Only
  the last field of a main object may be a flexible-size array.
- **Object**: a heterogeneous, ordered container of fields.
- **Field**: a single data element of a determined type.
- **Limb**: a 16-bit (2-byte) unit. Every field and size measurement is
  expressed in limbs. Limbs are the minimum addressable unit of an ISBF
  message.
- **Slot**: the fixed-size allocation (in limbs) for a field or container,
  declared in the dialect. Every non-flexible-array construct is fixed-size
  and zero-padded when unused.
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
necessary to calculate the ceiling of the coeffient of the amount of bytes
divided by 2, or `limbs = ceil(bytes / 2)`. In consequence, one can also
calculate how many bytes do occupy a certain amount of limbs by multiplying them
by 2, or `bytes = limbs * 2`.

A single field may be composed of multiple limbs, and may also subdivide them to
hold individual pieces of the data that composes it, which will be called its
sections.

### {3.1} 3.1 Endianness

All limbs will be encoded in little-endian byte order unless they compose the
payload of a:

- Container data field `container` section (see [section 4.2.2][4.2.2]).
- Bitfield structural field subfield (see [section 4.3.1][4.3.1]).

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

marker fields are constants that the ISBF uses to signal specific sections or
states of the file, and they always occupy a single limb, which happens to be
their ID.

#### {4.1.1} 4.1.1 Padding

The padding marker is used to signal that there is no information in the section
of the message that is being read, and its ID is `0x0000`.

If the padding marker is found on the position of the ID of an structural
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
Its ID is `0xFFFE`

### {4.2} 4.2 Data fields

Data fields contain the actual numerical, boolean, binary and textual data of
the message, and, depending on their structure, they can be subclassied in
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
| **Limbs**   |      2     |    Fixed  |

Container data fields store BLOBs and text in a fixed amount of limbs, which
may not be fully used, so in order to know how many limbs of the container
section are actually used, a single used sized section, that contains an integer
with the amount of limbs of the container that are actually used, whose sign
indicates whether the last limb is fully used or only its first byte: positive
for a full limb, negative for half the limb.

### {4.3} 4.3 Structural fields

Structural fields contain other fields, may them be marker fields or data fields,
and they are the ones that will be used by the user to describe and use their own
dialects of the ISBF.

#### {4.3.1} 4.3.2 Objects

| **Section** |   ID   | Subfield N | Subfield N+M |
| :--------:  | :----: | :--------: | :----------: |
| **Limbs**   |    1   |    Fixed   |     Fixed    |

Objects contain both data fields and structural fields within them as their
subfields, and are the basic instanceable unit by a dialect. The amount of
subfields they can contain is limited to 10, so in order to expand beyond this
limit, nesting objects is necessary.

Each subfield may vary in size and structure at the definition of the object,
but their ordering remain constant in the object, and the sum of it's sizes
plus 1 becomes the total object size, which can be expressed as
`limbs = 1 + sum(subfields)`.

#### {4.3.2} 4.3.3 Variants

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

#### {4.3.3} 4.3.4 Arrays

| **Section** |   ID   |   Size   |    Objects or Variants    |
| :--------:  | :----: | :------: | :-----------------------: |
|  **Limbs**  |    1   |     2    | Element size * array size |

Arrays serve as a way to contain multiple elements of the same type inside a
single slot, by creating a slot big enough to contain the specified number of
instances and subdividing it to place one after the other. In this sense, an
array size can be obtained from multiplying the size of a single element by the
number of supported instances of the array, plus its metadata size, which could
be written as `limbs = 3 + (element size * array size)`.

Given that arrays use 2 limbs to hold the integer for the number of elements
they contain, they are able to hold a total of 2^31^ elements inside them
(`int32`). Of course, supporting a certain amount of elements doesn't mean that
all of them will be instanced, so the specified size marks how many elements
are instanced within the slots, in a sequential manner.

## {5} 5. ID pools and dialects

Fields of any class need to be identified by an ID which is set in the dialect
definition, but if multiple dialects where to coexist with their IDs inside the
same collection of IDs, collision would be inevitable, so ID pools are employed:
dedicated structures to keep the IDs associated to a certain dialect separated
from each other.

Pools may be built with any data structure that allows to separate the IDs of
each dialect so both can have the same without collision, but one way to model
them is to have a hash table of dialect magic bytes, whose value is the
reference to another hash table with its IDs and their semantic trees.

### {5.1} 5.1. The dialect object and definition pool

To declare a new dialect of the ISBF, a `dialect` object is used, which is
defined by the built in `Definition` dialect. As the dialect is not defined in a
separate file, but instead is built-in in the parser, this one must hardcode
the parsing routines based on the following layouts and descriptions:

1. **`dialect` object layout**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 0x0001        | Dialect's object ID                    |
| 1        | 2        | variable      | "Used Size" section of name container  |
| 3        | 128      | variable      | UTF-8 string with the dialect's name   |
| 131      | 1        | variable      | Major version of the dialect           |
| 132      | 1        | 0x0002        | Definitions array's ID                 |
| 133      | variable | variable      | Definition variant instances           |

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
| 0x0008   | variant      | Signed integers                                    |
| 0x0009   | variant      | Unsigned integers                                  |
| 0x000A   | variant      | Floating point numbers                             |
| 0x000B   | Object       | Packed limb

5. **`container data field definitions` (0x0005) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x000C   | variant      | Arbitrary length numbers                           |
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
| 0        | 1        | 0x0007        | Boolean value               ID         |

> Booleans can be direclty used to populate fields of other definitions by
> referencing this ID (0x0007). An additional definition is not performed.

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
| 1        | 1        | 0x0000 - x0003 | First half subdivision                |
| 2        | 1        | 0x0000 - x0003 | Second half subdivision               |

> A packet limb is essentially a precomputed bitfield where a limb it's split
> in two halves, and said halves are split depending the selected case:
>
> 0. A full byte
> 1. 2 nibbles
> 2. 1 nibble and 4 bits
> 3. 8 bits
>
> The biggest bitfield is placed before the smallest, in a LSB to MSB manner.
> **The bitfields are little-endian enconded**

12. **`arbitrary length numbers` (0x000C) variant allowed values**:

|  **ID**  |   **Type**   |                              **Name**              |
| :------: | :----------: | :------------------------------------------------- |
| 0x0013   | Object       | `natural`                                          |
| 0x0014   | Object       | `integer`                                          |

13. **`blob` container definition (0x000D)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |
| 0        | 1        | 

14. **`utf-8 string` container definition (0x000E)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |

15. **`object` structure definition (0x000F)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |

16. **`comment` structure declaration (0x0010)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |

17. **`variant` structure definition (0x0011)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |

18. **`array` structure definition (0x0012)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |

19. **`natural` container definition (0x0013)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |

20. **`integer` container definition (0x0014)**:

| **Limb** | **Size** | **Hex Value** |            **Semantic Value**          |
| :------: | :------: | :-----------: | :------------------------------------- |

### {5.2} 5.2. Binary structure of a dialect

## {5.3} 5.3. Textual representation (ISTF)

To textually represent a ISBF dialect, the following form is used:

```isft
# Comment
name: "Name of the dialect"
version: 1 # version of the dialect
<data field class> <ID> "<name>" # the name ends up as an ISBF comment for name
  <constraint>: <constraint value>
  <constraint>: <constraint value>
<structural field class> <ID> "<name>"
  fields: [
    <ID>
    <ID>
  ]
<structural field class> <ID> "<name>"
  <property>: <value>
  <property>: [
    <value>
    <value>
  ]
comment <ID>
  label: "description of the ID"
```

example:

```isft
name: "example dialect"
version: 1
int8 2 "number"
  min: 0
  max: 10
natural 3 "arb number"
  limbs: 3
  parity: 0 # doesn't matter
string 4 "text"
  limbs: 64 # 128 bytes
blob 5 "binary"
  limbs: 128 # 256 bytes
bitfield 6 "bytes"
  widths: [
    8
    8
  ] # 1 limb
object 7 "bloated"
  main: true
  fields: [
    2
    3
    4
    5
    6
  ] # 1 + 1 + 3 + 64 + 128 + 1 = 197 limbs = 394 bytes
object 8 "lean"
  fields: [
    5
  ] # 1 + 128 = 129 limbs = 258 bytes
variant 9 "indecisive"
  allowed: [
    7
    8
  ] # 7 > 8 -> limbs = 197
array 10 "list of 197 limbs slots"
  type: 9
  size: 10 # limbs = 1 + (197 limbs * 10) = 1971
object 11 "simple"
  main: true
  fields: [
    10
  ]
```

To textually represent a ISBF message, the following form is used:

```isft
use <dialect's magic bytes>
# use "<dialect's name>"
# One could also just embed the dialect and skip using `use`
<ID or name of a main object>
  <literal value of field type>
  <literal value of field type>
  <ID or name of sub-object>
    <literal value of field type>
    <literal value of field type>
```

examples:

```isft
use "example dialect"
"bloated" # or simply 7
  5
  100
  "example string"
  xFFxFFx00xFFxFF
  xFFxFF
```

```isft
use "example dialect"
11
  [
    "lean"
      x43x49
    "lean"
      x54x66x78x12
    "bloated"
      3
      10
      "string"
      xFFxFFx00xFFxFF
      xFFxFF
  ]
```

## {6} 6. Main binary structure

## {8} 8. Examples

### {8.1} 8.1. Single record file

### {8.2} 8.2. Multi record file

### {8.3} 8.3. Communication protocol

### {8.4} 8.4. Columnar store

### {8.5} 8.5. Row store

## {9} 9. Error handling and trace events

## {10} 10. Security

## {11} 11. Notes

### 3.2 Interpreting the magic bytes

The 4-byte magic byte sequence `['I','S','B','F']`, interpreted as a
little-endian `uint32`, has the value `0x46425349`. This value doubles as an
endianness sanity check: a big-endian reader interpreting the same bytes as a
`uint32` would obtain `0x49534246`, which does not match. ISBF mandates that
readers detect this mismatch and reject the message as an endianness
violation.

## 4. Main binary structure

| **Section**       | Header |   Data   |
| ----------------- | ------ | -------- |
| **Size in bytes** |   16   | variable |

An ISBF message is divided into:

1. **Header**: the magic bytes and version for both the ISBF format and the
   dialect.
2. **Data**: the payload.

### 4.1 Header section

| **Field**         | Magic bytes | Version | Dialect's MB | Dialect's version |
| ----------------- | ----------- | ------- | ------------ | ----------------- |
| **Size in bytes** |      4      |    2    |       8      |         2         |

- **Magic bytes**: `['I','S','B','F']`.
- **Version**: a `uint16` carrying the major version of the ISBF
  specification.
- **Dialect's magic bytes**: the eight bytes derived from the dialect's name
  as declared in its `dialect` object. Derivation: encode the name as UTF-8,
  hash with SHA-256, take the first 8 bytes of the digest.
- **Dialect's version**: a `uint16` carrying the major version of the dialect.

The header identifies which dialect is being read. When a message's main
object is a `dialect` object (`0x0001`), that message provides the dialect
definition for the dialect identified by the header.

### 4.2 Data section

The data section begins with a main object (`is_main = true`) or a `dialect`
object (`0x0001`) acting as the main object itself.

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


## 6. The `Definition` pool

ISBF has no separate built-in types section or dialect-sharing dialect.
Instead, the **`Definition` pool** (`0x0002`–`0x0016`, plus shared constant
IDs) defines the comment object, structural definition objects, and built-in
constraint objects used inside a `dialect` object (`0x0001`).

### 6.1 Comment, structural definitions, and constraint objects

- **`0x0002` — Comment object**: built-in object with three fields (IDs
  omitted inside the object):
  1. `target_id` (`uint16`, 1 limb): `0x0000` (unattached/general comment),
     `0x0001` (targets the `dialect` object itself), or `0x0002`–`0xFFFD`
     (targets a definition in the dialect's `Dialect` pool).
  2. `kind` (`uint8`, 1 limb, lower byte): `0x00` (description/documentation),
     `0x01` (name of the target). If `target_id = 0x0001` and `kind = 0x01`,
     the parser MUST reject the message with a hard error (`0x08` if
     embedded, `0x0B` if standalone/pre-shared), because the dialect name is
     declared directly in the `dialect` object (`0x0001`)[span_10](start_span)[span_10](end_span).
  3. Text container (`int64` limb-size + fixed **128-limb** text slot).
- **`0x0003` — Object definition**: declares `type_id` (`0x0002`–`0xFFFD` in
  the `Dialect` pool), `is_main` (`uint16` boolean: `0x0000` = false,
  `0x0001` = true), `field_count` (`uint16`, `1`–`10`), and a fixed-size
  array of **10** member field variant slots (referencing constraint objects
  or structural type IDs in the `Dialect` pool; unused slots zero-padded).
- **`0x0004` — Bitfield definition**: declares `type_id` (`0x0002`–`0xFFFD`
  in the `Dialect` pool), `subfield_count` (`uint16`, `1`–`16`), and a
  fixed-size array of **16** subfield width slots (`1`–`15` bits each; unused
  slots zero-padded). Limb count is `ceil(sum(active widths) / 16)`.
- **`0x0005` — Variant definition**: declares `type_id` (`0x0002`–`0xFFFD`
  in the `Dialect` pool), `option_count` (`uint16`, `1`–`10`), and a
  fixed-size array of **10** allowed **Object** (or composed **Variant**)
  type IDs (`0x0002`–`0xFFFD` in the `Dialect` pool; unused slots
  zero-padded).
- **`0x0006` — Array definition**: declares `type_id` (`0x0002`–`0xFFFD` in
  the `Dialect` pool), `max_elements` (`uint64`), and a single
  `element_type_id` (`0x0002`–`0xFFFD` in the `Dialect` pool) resolving to an
  **Object** or **Variant** definition.

Constraints are treated as built-in objects. Every constraint definition
starts with a `type_id` field (`uint16`, `0x0002`–`0xFFFD` in the `Dialect`
pool) immediately after its definition ID (`0x0007`–`0x0016` in the
`Definition` pool):

- **`0x0007` — `uint8` constraint**: `type_id`, `min` (`uint8`), `max`
  (`uint8`), `parity` (`uint16`: 0=any, 1=even, 2=odd), `multiple_of`
  (`uint8`; 0=none).
- **`0x0008` — `uint16` constraint**: `type_id`, `min` (`uint16`), `max`
  (`uint16`), `parity` (`uint16`), `multiple_of` (`uint16`; 0=none).
- **`0x0009` — `uint32` constraint**: `type_id`, `min` (`uint32`), `max`
  (`uint32`), `parity` (`uint16`), `multiple_of` (`uint32`; 0=none).
- **`0x000A` — `uint64` constraint**: `type_id`, `min` (`uint64`), `max`
  (`uint64`), `parity` (`uint16`), `multiple_of` (`uint64`; 0=none).
- **`0x000B` — `int8` constraint**: `type_id`, `min` (`int8`), `max`
  (`int8`), `parity` (`uint16`), `multiple_of` (`int8`; 0=none).
- **`0x000C` — `int16` constraint**: `type_id`, `min` (`int16`), `max`
  (`int16`), `parity` (`uint16`), `multiple_of` (`int16`; 0=none).
- **`0x000D` — `int32` constraint**: `type_id`, `min` (`int32`), `max`
  (`int32`), `parity` (`uint16`), `multiple_of` (`int32`; 0=none).
- **`0x000E` — `int64` constraint**: `type_id`, `min` (`int64`), `max`
  (`int64`), `parity` (`uint16`), `multiple_of` (`int64`; 0=none).
- **`0x000F` — `float32` constraint**: `type_id`, `min` (`float32`), `max`
  (`float32`).
- **`0x0010` — `float64` constraint**: `type_id`, `min` (`float64`), `max`
  (`float64`).
- **`0x0011` — Natural constraint (fixed limb count)**: `type_id`,
  `limb_count` (`uint16`), `min_pow10` (`uint16`), `parity` (`uint16`).
- **`0x0012` — Integer constraint (fixed limb count)**: `type_id`,
  `limb_count` (`uint16`), `min_pow10` (`uint16`), `parity` (`uint16`).
- **`0x0013` — Rational constraint (fixed limb counts)**: `type_id`,
  `num_limbs` (`uint16`), `den_limbs` (`uint16`), `min_pow10` (`uint16`),
  `parity` (`uint16`), `must_be_reduced` (`uint16`: 0 or 1).
- **`0x0014` — BLOB constraint**: `type_id`, `min_limbs` (`uint64`),
  `max_limbs` (`uint64`, **required**; sets the fixed limb count of the
  container's value slot alongside its 4-limb `int64` `Size` prefix).
- **`0x0015` — UTF-8 string constraint**: `type_id`, `min_limbs` (`uint64`),
  `max_limbs` (`uint64`, **required**; sets the fixed limb count of the
  container's value slot alongside its 4-limb `int64` `Size` prefix),
  `range_count` (`uint16`, `0`–`10`; `0` means all valid Unicode scalar
  values are allowed), and up to **10** `{start: uint32, end: uint32}`
  ranges.
- **`0x0016` — Boolean constraint**: `type_id` only. No further constraint
  fields exist; a boolean is strictly a `0x0000` or `0x0001` limb.

## 7. The `dialect` object (`0x0001`)

There is no separate built-in dialect just for sharing dialects. Instead, the
header identifies which dialect is being read, and finding a `dialect` object
(`0x0001`) as the main object (or as the first field of a main object)
indicates the dialect definition for that dialect.

### 7.1 Structure and placement of the `dialect` object (`0x0001`)

A `dialect` object (`0x0001`, `is_main = true`) contains:
1. Object ID limb `0x0001`.
2. Dialect name container (Data class; ID omitted inside the object): 4-limb
   `int64` `Size` + fixed **128-limb** text slot (`132` limbs total), whose
   SHA-256 first 8 bytes MUST match the header's Dialect MB.
3. Dialect version (`uint16`, Data class; ID omitted inside the object), which
   MUST match the header's Dialect version.
4. Definitions array (Structural class; ID carried), containing structural
   definitions (`0x0003`–`0x0006`), comment objects (`0x0002`, with
   `target_id != 0x0001` or `kind != 0x01`), and constraint objects
   (`0x0007`–`0x0016`), each starting with its `type_id` (`0x0002`–`0xFFFD`)
   immediately after its definition ID to assign its ID in the dialect's
   `Dialect` pool.

A `dialect` object (`0x0001`) may appear **only** as the main object itself
(limb 0 of the data section) or as the **first field** of a main object (limb
1 of the data section), guaranteeing it is in the first or second limb of the
data section.

### 7.2 Worked example (`io.intrashell.example.person`)

Consider a dialect named `io.intrashell.example.person` (version `1`)
defining a main `Person` object (`type_id = 0x0100`, `is_main = true`) with
two fields:
- `name`: UTF-8 string constraint (`0x0015`, `type_id = 0x0101`),
  `min_limbs = 0`, `max_limbs = 32` (fixed 32-limb value slot + 4-limb
  `int64` `Size`), `range_count = 0`.
- `age`: `uint8` constraint (`0x0007`, `type_id = 0x0102`), `min = 0`
  (`uint8`), `max = 255` (`uint8`), `parity = 0`, `multiple_of = 0`
  (`uint8`).

Element limb sizes in the definitions array:
- `0x0015` UTF-8 string constraint (`0x0101`): `1 + 1 + 4 + 4 + 1 + 40 = 51` limbs.
- `0x0007` `uint8` constraint (`0x0102`): `1 + 1 + 1 + 1 + 1 + 1 = 6` limbs.
- `0x0003` Object definition (`0x0100`): `1 + 1 + 1 + 1 + 10 = 14` limbs.
- `0x0002` Comment object (`target_id = 0x0100`, `kind = 0x00`): `1 + 1 + 1 + 4 + 128 = 135` limbs.

The largest element is **135 limbs**, so each slot in this definitions array
is sized to **135 limbs** (zero-padded).

Inside the `dialect` object (`0x0001`):
1. The **Header** (16 bytes) has magic `['I','S','B','F']`, ISBF version `1`,
   Dialect MB `SHA-256("io.intrashell.example.person")[0..8]`, and Dialect
   version `1`.
2. The **Data section** begins with `0x0001` (`dialect` object ID), followed
   by the dialect name container (`Size = +14`, 128-limb slot containing
   `io.intrashell.example.person`, no ID limb), version `1` (`uint16`, no ID
   limb), and the definitions array (with its ID limb; 135-limb slots)
   containing:
   - Constraint definition `0x0015` followed immediately by
     `type_id = 0x0101` (`51` limbs, padded to `135` limbs).
   - Constraint definition `0x0007` followed immediately by
     `type_id = 0x0102` (`6` limbs, padded to `135` limbs).
   - Object definition `0x0003` followed immediately by `type_id = 0x0100`
     (`is_main = true`, `field_count = 2`, 10-slot member array referencing
     `0x0101` and `0x0102`; `14` limbs, padded to `135` limbs).
   - Optional Comment object `0x0002` with `target_id = 0x0100` and
     `kind = 0x00` (description), `Size`, and 128-limb text slot (`135`
     limbs).
3. The message ends with `0xFFFF`.

A `Person` message under this dialect begins with its 16-byte header,
followed in the data section by `0x0100` (`Person` object ID), `name`
(`int64` limb-size + fixed `32`-limb slot, no ID limb), `age` (`uint8` value
in 1 limb, no ID limb), and `0xFFFF`.

## 8. Error handling and trace events

The parser reports its state through 8-bit codes across four categories:

- **Success (`0x01`)**: clean parse completion.
- **Trace events (`0x02`–`0x24` subset)**: informational events emitted only
  when tracing is enabled; never returned as errors.
- **Hard errors**: parse failures that prevent further parsing; parser MUST
  stop immediately and return the code.
- **Parseable errors**: parse failures that permit continued parsing; caller
  may inspect partial results and decide whether to abort, log, or recover.

### 8.1 Success

| Code   | Name | Category |
| ------ | ---- | -------- |
| `0x01` | Ok   | Success  |

### 8.2 Trace events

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
| `0x12` | Found bitfield field                | Trace    |
| `0x13` | Found bitfield's subfield           | Trace    |
| `0x14` | Bitfield's subfield value is valid  | Trace    |
| `0x16` | Found object field                  | Trace    |
| `0x17` | Found variant field                 | Trace    |
| `0x18` | Variant field's value/ID is valid   | Trace    |
| `0x1A` | Found array field                   | Trace    |
| `0x1B` | Array field's size is valid         | Trace    |
| `0x1D` | Found padding/skip field            | Trace    |
| `0x1F` | Found file termination field        | Trace    |

### 8.3 Hard errors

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

### 8.4 Parseable errors

| Code   | Name                                 | Category  |
| ------ | ------------------------------------ | --------- |
| `0x06` | Unrecognized dialect's MB            | Parseable |
| `0x0E` | Atomic field's value is invalid      | Parseable |
| `0x11` | Container field's size is invalid    | Parseable |
| `0x15` | Bitfield's subfield value is invalid | Parseable |
| `0x19` | Variant field's value/ID is invalid  | Parseable |
| `0x1C` | Array field's size is invalid        | Parseable |
| `0x1E` | Found padding/skip at an ID limb     | Parseable |
| `0x20` | Found file termination prematurely   | Parseable |
| `0x21` | Found WIP field                      | Parseable |
| `0x22` | Unrecognized ID                      | Parseable |
| `0x23` | Couldn't allocate more space         | Parseable |

### 8.5 Numbering stability

Error code assignments are stable across revisions. New codes may be added at
`0x27` and above; existing codes will not be reassigned. Implementations may
add implementation-specific diagnostic codes at `0x80` and above if clearly
documented.

## 9. Security

### 9.1 Integer overflow in field size

A parser MUST reject messages in which any field's `Size` section exceeds the
bounds of the field, emitting `0x11` for containers and `0x1C` for arrays.

### 9.2 Recursive object definitions

A parser MUST reject dialect definitions with cyclic/self-referential nesting
at the same taxonomical level, emitting `0x08` for embedded `dialect` objects
(`0x0001`) and `0x0B` for standalone/pre-shared dialect definitions.

### 9.3 Header and dialect mismatch

When reading a `dialect` object (`0x0001`), a parser MUST derive the magic
bytes from the dialect's 128-limb name field (first 8 bytes of SHA-256) and
compare both the derived magic bytes and the dialect version against the
header's Dialect MB and Dialect version. If either does not match, the parser
MUST stop immediately and emit hard error `0x26` (*Header and dialect don't
match*).

### 9.4 Dialect magic byte collision

Because dialect magic bytes are derived by truncating SHA-256 to 8 bytes,
parsers MUST support:
- Opening with a pre-shared dialect and ignoring embedded `dialect` objects
  (default).
- Opening and parsing with an embedded `dialect` object (when present in
  limb 0 or limb 1 of the data section).
- Opening and ignoring dialect definitions (inspection mode).

### 9.5 Embedded dialect size limit

Parsers MUST accept a per-call size limit (default **1 MB**) for reading a
`dialect` object (`0x0001`) before parsing it, rejecting oversized
definitions with hard error `0x09`.

### 9.6 Fixed-size array allocation bounds

Parsers MUST accept a per-call **allocation budget** (defaulting to the
embedded-dialect limit, 1 MB) and perform a pre-flight size check across
object slots, fixed-size arrays, and variants before allocating or traversing
memory, returning `0x25` if exceeded.

### 9.7 File termination inside variants

`0xFFFF` MUST NOT appear as an allowed variant alternative or active variant
ID limb; if encountered within a variant field, the parser MUST emit `0x20`.

## 10. Notes

### 10.1 Versioning of ISBF and its dialects

Versions use `Major.Revision`, where `Major` identifies the format/dialect
revision enforced by parsers and `Revision` tracks specification document
revisions.

### 10.2 Design rationale

ISBF acts as a block-level metaformat substrate—below databases like SQLite
(no B-trees, query planner, or built-in WAL) and above pure field encoders
like ASN.1—so developers can build data stores, filesystems, and protocols on
a shared limb-aligned foundation.

### 10.3 Bootstrapping the `Definition` pool

The parser hard-codes the `Definition` pool rules (`0x0002`–`0x0016`),
constant IDs (`0x0000`, `0x0001`, `0xFFFE`, `0xFFFF`), and `0x0001` `dialect`
object layout so it can read any `dialect` object, construct the runtime
`Dialect` pool, and parse messages for that dialect.

### 10.4 Concurrency

Because `0xFFFE` (WIP) in memory/storage is not nanosecond-atomic across
threads/processes, parsers/writers should pair WIP markers with a lock-free
tracking structure (such as a lock-free circular list of in-flight slots) and
enforce sequential appends with a lock.

### 10.5 ACID and Storage Engine Primitives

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

### 10.6 Zero-copy design

Fixed slots, 16-bit limb alignment, little-endian layout, and `int64`
limb-size prefixes on containers enable direct pointer/slice reads without
deserialization. Bitfields require bit-masking and shifting to extract
subfields as naturals, and flexible trailing arrays on `is_main = true`
objects can shift offsets on append/shrink, so callers holding references
across mutations should re-resolve after writes.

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
[4.3.1]: #4.3.2
[4.3.1]: #4.3.3
[4.3.1]: #4.3.4
[5]: #5
[5.1]: #5.1
[6]: #6
[7]: #7
[8]: #8
[8.1]: #8.1
[8.2]: #8.2
[8.3]: #8.3
[8.4]: #8.4
[8.5]: #8.5
[9]: #9
[10]: #10
[11]: #11
