---
title: Linux md RAID Encoding for the Flexible File Version 2 Layout Type
abbrev: Linux md RAID Encoding
docname: draft-haynes-nfsv4-flexfiles-v2-linux-md-raid-latest
category: std
date: {DATE}
consensus: false
ipr: trust200902
area: Web and Internet Transport
workgroup: Network File System Version 4
keyword: Internet-Draft
stand_alone: true
pi:
- toc
- sortrefs
- symrefs
- docmapping
- comments
venue:
  group: Network File System Version 4
  type: Working Group
  mail: nfsv4@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nfsv4/
  github: loghyr/flexfiles-v2-linux-md-raid
author:
- ins: T. Haynes
  name: Thomas Haynes
  email: loghyr@gmail.com
  org: Hammerspace
normative:
  I-D.haynes-nfsv4-flexfiles-v2:
    title: Parallel NFS (pNFS) Flexible File Layout Version 2
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-10
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-10
    display: BASE
  I-D.haynes-nfsv4-flexfiles-v2-chunks:
    title: Chunk Substrate and Operations for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-chunks-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-chunks-00
    display: CHUNKS
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    display: ENCODINGS
  I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde:
    title: Reed-Solomon Vandermonde Encoding for the Flexible File Version 2
      Layout Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde-00
    display: RS
  I-D.haynes-nfsv4-flexfiles-v2-xor-parity:
    title: XOR Parity Encoding for the Flexible File Version 2 Layout Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-xor-parity-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-xor-parity-00
    display: XOR
informative:
  I-D.haynes-nfsv4-flexfiles-v2-requirements:
    title: Requirements and Rationale for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-requirements-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-requirements-00
    display: REQUIREMENTS
  LINUX-RAID6:
    title: Linux kernel software RAID (md/raid6) -- lib/raid6
    author:
    - name: H. P. Anvin
    - org: Linux kernel contributors
    target: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/lib/raid6
    date: false
submissiontype: IETF

--- abstract

This document specifies the Linux md RAID encoding for the Flexible File Version 2 Layout Type.
It is part of a family of specifications extending Parallel NFS
(pNFS), which separates metadata management from data access.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

Parallel NFS (pNFS) separates file metadata management from data
access on storage devices. This document specifies the Linux md RAID encoding for the Flexible File Version 2 Layout Type.

The layout and chunk protocol are specified in
{{I-D.haynes-nfsv4-flexfiles-v2}} and
{{I-D.haynes-nfsv4-flexfiles-v2-chunks}}.

The encoding framework and registry are specified in
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}.

In this document, k is the number of data shards and m is the
number of parity shards in an encoded stripe.

# Requirements Language

{::boilerplate bcp14-tagged}

# FFV2_ENCODING_LINUX_MD_RAID {#sec-encoding-linux-md-raid}

## Overview

FFV2_ENCODING_LINUX_MD_RAID is the Linux kernel md/raid6 P + Q
double-parity encoding, evaluated in GF(2^8) with primitive
polynomial `x^8 + x^4 + x^3 + x^2 + 1` (encoded as `0x1d` when
the implicit degree-8 term is dropped, `0x11d` when it is
kept).  Parameters: k in the range 2 to 253, m fixed at 2.

The encoding produces two parity shards.  P is the bitwise XOR
of every data shard (identical to FFV2_ENCODING_XOR_PARITY's
parity, see {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-xor-parity}}).  Q is a weighted sum
`sum(g^i * data_i)` in GF(2^8) with `g = 2`.  The construction
is bit-for-bit compatible with Linux kernel `lib/raid6`
{{LINUX-RAID6}} and with FFV2_ENCODING_RS_VANDERMONDE at m<=2
(see {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}}).

The k=1 case (a single data shard with P and Q) is degenerate
and MUST NOT be used with FFV2_ENCODING_LINUX_MD_RAID.  Callers
who need triple-mirror semantics MUST use
FFV2_ENCODING_REPLICATED with N=3 instead.

## LINUX_MD_RAID Galois Field Arithmetic

All LINUX_MD_RAID operations are performed over GF(2^8), the
Galois field with 256 elements.  Each element is represented
as a byte.

Irreducible Polynomial:
:  The field is constructed using `x^8 + x^4 + x^3 + x^2 + 1`,
encoded as `0x1d` when the implicit x^8 term is dropped (Linux
md convention), or `0x11d` when it is kept (RS Vandermonde
convention in {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}}).  Both encodings refer to
the same field; only the notation differs.

Primitive Element:
:  `g = 2`.  Powers of `g` cycle through GF(2^8) \ {0} with
period 255.

Addition:
:  Bitwise XOR.

Multiplication:
:  Via log/antilog tables in the reference implementation, or
SIMD vector multiply in modern kernels.  See the Linux kernel
`lib/raid6/{int.uc, sse2.c, altivec.uc, ...}` sources
{{LINUX-RAID6}} for the canonical implementation.

## LINUX_MD_RAID Encoding

Given k data shards, each of shard_len bytes, encoding
produces two parity shards P and Q, each shard_len bytes:

~~~
For each byte position j in [0, shard_len):
  P[j] = data[0][j] XOR data[1][j] XOR ... XOR data[k-1][j]
  Q[j] =         1 * data[0][j]
           XOR   g * data[1][j]
           XOR g^2 * data[2][j]
           XOR ...
           XOR g^(k-1) * data[k-1][j]
~~~

where multiplication is in GF(2^8) and `g = 2`.  All shards
(data, P, and Q) are the same size.

The P row is identical to FFV2_ENCODING_XOR_PARITY's parity by
construction; the two encodings share the P computation.  The
Q row is the m=2 P + Q construction from {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}},
and produces byte-identical output to
FFV2_ENCODING_RS_VANDERMONDE at m=2.

## LINUX_MD_RAID Recovery

LINUX_MD_RAID tolerates up to two concurrent shard losses (any
two of the k + 2 shards).

Single-shard failure:
:  If only P or only Q is missing, recompute from the k intact
data shards using the encoding step above.
:  If exactly one data shard `data[i]` is missing but both P
and Q are intact, prefer the P-only recovery (cheaper): XOR
all surviving shards (k-1 data plus P) to recover `data[i]`.

Dual-shard failure:
:  If two data shards are missing, use both P and Q to solve a
2x2 linear system in GF(2^8) per byte position.  See the Linux
kernel `lib/raid6/recov.c` for the canonical solver.
:  If one data shard and one parity shard are missing, first
recover the data shard using the intact parity row (as in the
single-shard case), then recompute the missing parity from the
reconstructed data.

Loss of three or more shards is unrecoverable under
LINUX_MD_RAID.  Deployments requiring m >= 3 fault tolerance
MUST use FFV2_ENCODING_RS_VANDERMONDE.

## LINUX_MD_RAID Interoperability

FFV2_ENCODING_LINUX_MD_RAID is wire-compatible with
FFV2_ENCODING_RS_VANDERMONDE at m <= 2 by construction: both
encoders emit byte-identical P and Q for the same (k, data)
input at m <= 2.

- At m = 1, LINUX_MD_RAID's P row equals RS_VANDERMONDE's m=1
  parity and equals XOR_PARITY's parity (see
  {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-xor-parity}}).
- At m = 2, LINUX_MD_RAID's P + Q equals RS_VANDERMONDE's m=2
  P + Q rows byte-for-byte.

RS_VANDERMONDE joined the m <= 2 wire-compat set as a
wire format revision in the Reed-Solomon specification: its m <= 2 parity rows
are the hand-crafted P/Q construction rather than the
normalized-Vandermonde bottom rows RS uses at m >= 3.  See
{{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}} for the RS construction and its
interoperability parameters.

A client implementing either LINUX_MD_RAID or RS_VANDERMONDE
at m <= 2 can consume the other without re-encoding, provided
the (k, m) geometry matches.

## LINUX_MD_RAID Interoperability Test Vectors

At `m = 2` the LINUX_MD_RAID P + Q construction produces
byte-identical output to FFV2_ENCODING_RS_VANDERMONDE for the
same input, so the two encodings share one test vector:
{{Section 3.7.2 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}}, computed with `k = 3`, `m = 2`,
`shard_len = 1`.  This is the wire-compat property in action:
an implementation whose LINUX_MD_RAID output matches those
bytes is producing the same wire encoding as RS_VANDERMONDE
at m=2.

## LINUX_MD_RAID Shard Sizes

All LINUX_MD_RAID shards (data, P, Q) are exactly shard_len
bytes.  chunk_size equals shard_len for every mirror in the
layout.  Total storage overhead is `2/k` of payload.  The
worked configurations are those of RS_VANDERMONDE at m = 2:
see {{Section 3.8 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}}.

# Security Considerations

An encoding provides redundancy against data loss. It does not
authenticate a writer or establish the integrity of reconstructed
data. The chunk checksum, authorization, and repair validation
requirements in {{I-D.haynes-nfsv4-flexfiles-v2-chunks}} and
{{I-D.haynes-nfsv4-flexfiles-v2}} apply to each encoding defined here.
An implementation validates the layout's geometry and bounds
before allocating buffers or processing encoded data.

# IANA Considerations

This document supplies the encoding specification for values
7 (FFV2_ENCODING_LINUX_MD_RAID)
in the registry established by
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}. The registry
document contains the initial assignment table.

--- back

# Acknowledgments
{:numbered="false"}

The contributors to the original flexible file v2 layout draft
made these specifications possible. The full acknowledgments
appear in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.
