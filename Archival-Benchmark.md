# Benchmark - Archival Data Scanning

While designed primarily for realtime communication between production trading
processes, ProtoJIT is also well-suited to being a persistence format used
for data archival and access. This is similar in spirit to Protobuf, originally
by Google.

Internally at Old Mission, we have already benchmarked ProtoJIT for the realtime
use case, and it has passed all of our acceptance tests for wider adoption. This
document is a writeup of benchmarking and acceptance testing ProtoJIT for the
other use case, data archival and access.

**This test aims to measure ProtoJIT decode throughput, in GB/s, of
reading archival data, for a scenario that we think should favor the incumbent method,
C-Structs.**

## Scenario

We start with a stream of messages of the following schema:

```rust
struct Event {
  timestamp: uint64;
  index: uint32;
  tag: uint8[30];
  param0: uint32;
  param1: uint32;
}
```

We have a file with approximately 50m of these events, with a small framing format,
usually something like length-prefixed, where the length is represented as a `uint16`
in little-endian format.

We take this stream of messages, process each one serially, and performing some simple
math on an aggregation of the `index` and `param1` fields. Conceptually:

```Python
total: int = 0
for msg in stream_of_messages():
  if msg.index == TARGET_VALUE:
    total += msg.param1
```

Since we only read a few fields out of our message, we believe this query pattern
will be more advantageous to the C-Struct method, which is a zero-copy interface
for reading packed data. If we used a message with other features like ProtoJIT's
dynamically sized strings or variant outlining, we would expect ProtoJIT to meet
or exceed C-Struct based approaches.

## Methodology

For this test, we took care to ensure the C-Structs data stream is _bitwise identical_
to the datastream produced and decoded by ProtoJIT. The _only_ difference between them
is that the C-Structs test uses a zero-copy accessor (casting byte arrays as structures,
and dereferencing fields) and ProtoJIT does not currently have a zero copy API. Again,
note that this test is structured to see how ProtoJIT compares against a case we think
the C-Struct approach is optimal for. It does not use any of the advanced ProtoJIT features
like variable-length strings or variant outlining.

Finally, as a means of comparison, we also convert this data stream to CSV (comma-separated
value) format and parse it with our internal delimited data library.

| Storage | Size (normalized) | Description |
|-----------|-------------------|--------------|
| ProtoJIT | 1.00 | `uint16` length-prefixed ProtoJIT messages |
| C-Structs | 1.00 | `uint16` length-prefixed C-struct translation of the PJ schema |
| CSV | 1.58 | Comma-separated value data, 1 row/record per message |

* All "raw" benchmarks use files stored in a `tmpfs` partition, usually `/dev/shm`
* All "compressed" benchmarks use `zstd -3` compressed files, also stored in a `tmpfs` partition
* All processing is done via 1 process/thread, pinned to a specific CPU core, with hyperthreading disabled.
* CPU architecture is a Skylake-generation Intel Xeon, with all native code compiled against this architecture.
* NOTE: Exact file sizes are not reported.

**IMPORTANT** All IO is performed with "normal" buffered IO via the `read` syscall, with a buffer size
of 1MiB. This may be slightly counterintuitive, but the typical case at scale in data storage systems
is reading compressed data, where we want to both keep a relatively small virtual memory footprint
and "stream" data instead of assume it will all fit in memory at once.

## Raw Results

* warmup passes (not measured) 2
* sample passes (measured) 10
* All times are in seconds, reported as `{user}, {total}` due to the above note on IO.
* All summary data is computed using the min/best time.

| Name | Elapsed Time (best) User/Total | Mean + Std. Deviation | Bytes per Cycle[0] | CPU Throughput (3GHz) |
|------|----------|--------|--------|---------|
| ProtoJIT | 0.390, 1.028|1.038±0.008|3.122|9.366 GB/s|
| C-Structs | 0.242, 0.918|0.930±0.011|5.043|15.128 GB/s|
| CSV | 2.283, 3.077|3.123±0.032|0.809|2.427 GB/s|

## Compressed Results

* sample settings as above
* all input files still reside on a `tmpfs` mount in `/dev/shm`
* all input files were compressed with `zstd -3 {path}` using Zstandard v1.4.5

| Name | Elapsed Time (best) User/Total | Mean + Std. Deviation | Bytes per Cycle[0] | CPU Throughput (3GHz) |
|------|----------|--------|--------|---------|
| ProtoJIT | 3.832, 3.921|4.009±0.053|0.318|0.954 GB/s|
| C-Structs | 3.693, 3.771|3.833±0.054|0.330|0.989 GB/s|
| CSV | 7.630, 7.725|7.788±0.072|0.242|0.726 GB/s|

Also of relevance is the normalized file sizes that these methods process (compressed
variant of the table in the _Methodology_ section above):

| Storage | Size (normalized) |
|-----------|-------------------|
| ProtoJIT | 1.00 |
| C-Structs | 1.00 |
| CSV | 1.21 |

## Conclusion

In the raw benchmarks, C-Structs are currently about 1.6x faster than ProtoJIT. I believe this is 100%
due to the single-copy nature of ProtoJIT's decode APIs, which require copying the message contents
into another buffer that is then "decoded" into the in-memory representation. So, if only 1 field is
accessed, the entire message must still be copied and decoded. Compare this to the C-Struct approach
where we know the layout ahead of time, and if just 1 field is required, only those bytes must be eg:
copied into a register. Please note that this is an implementation detail, not a fundamental requirement
of ProtoJIT's model, and a proposal for a zero-copy API has been documented in [#96](https://github.com/oldmission/protojit/issues/96#issuecomment-1191665511).

When processing Zstd-compressed data (consuming buffers output by Zstd's streaming decompression
interface), the results are much closer in absolute terms because the runtime is dominated by
the time it takes the Zstd codec to run. As we expect from the raw benchmark, C-Structs are still
faster given the lack of a zero-copy API from ProtoJIT, but the absolute difference is a bit over
3% in terms of execution speed. 

We conclude that during real-world uses, ProtoJIT is nearly as performant as the theoretical best
performance possible ("C-Structs" that only copy what bytes are actually required). Since ProtoJIT
will eventually get a zero-copy API, and it provides _many_ benefits over hand-rolled struct definitions,
this benchmark proves that if you're willing to pay the very slight[1] performance hit, ProtoJIT
can serve as a persistence format.

[1]: This test is structured to be both indicative of a "real world query" we know we internally
     run on datasets like this, but almost assuredly gives C-Structs an advantage since our use
     of the messages is sparse - we only read about 9 bytes out of a 72 byte message. As that
     ratio increases, the relative disadvantage of ProtoJIT lessens, but will still be behind
     C-Structs without a zero-copy API, _IF_ users are not benefitting from dynamic string sizing
     and other features that give ProtoJIT an advantage.