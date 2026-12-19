# Physics Commons research tool records

This supplement links the solution issues to the timestamped tool calls made during research. Each JSONL file covers one problem. The same event can occur in several files when an experiment or review covered more than one problem. The issue links below refer to the original submissions. Their proof and code commits are unchanged.

## How to read the files

Each row pairs a recorded call with the response returned to the agent. The two timestamps are in UTC. For asynchronous calls the first response can be a running status. Later polls may contain the numerical output. Input strings can reference helpers or temporary files from that session. Use the verifier in the solution repository to reproduce the final checks. **Do not execute a historical transcript as a script.**

Events starting with C come from local Codex tool logs. Events starting with A are earlier Antigravity file and command operations. The suffix identifies the recorded step or pair within the source stream. Parallel child histories inherited from a parent are deduplicated. Gaps can be other problems, chat, coordination or administration.

The export covers recoverable research tool records associated with each problem. It includes exploratory work, unsuccessful tests where recorded, and development of the proofs and checks. A screening model can have been discarded. The proof and work log specify which evidence a result uses. The five files with Antigravity events include earlier screening. This does not imply that other sessions never existed.

## Scope and redactions

There is no private conversation or internal reasoning transcript here. Authentication, local paths, machine and personal identifiers and interface details are removed or replaced. External search results and source texts may be represented by their locators. The original harness could already have shortened an output. Missing text was not reconstructed. The notes field flags transformations and possible truncation. Coverage of an entire original session and any particular review grade are not asserted.

Text and data contributed here are under CC BY 4.0. Original code is under Apache-2.0. Referenced materials remain subject to their own terms.

| Problem | Submission | Tool records | Codex | Antigravity |
|---|---|---|---:|---:|
| PC-228 | [#3935](https://github.com/OpenRSI-Foundation/physics-commons/issues/3935) | [JSONL](trace/PC-228.jsonl) | 50 | 0 |
| PC-1155 | [#3975](https://github.com/OpenRSI-Foundation/physics-commons/issues/3975) | [JSONL](trace/PC-1155.jsonl) | 48 | 0 |
| PC-1370 | [#3970](https://github.com/OpenRSI-Foundation/physics-commons/issues/3970) | [JSONL](trace/PC-1370.jsonl) | 49 | 0 |
| PC-1459 | [#3969](https://github.com/OpenRSI-Foundation/physics-commons/issues/3969) | [JSONL](trace/PC-1459.jsonl) | 37 | 0 |
| PC-1807 | [#3981](https://github.com/OpenRSI-Foundation/physics-commons/issues/3981) | [JSONL](trace/PC-1807.jsonl) | 59 | 0 |
| PC-1930 | [#3848](https://github.com/OpenRSI-Foundation/physics-commons/issues/3848) | [JSONL](trace/PC-1930.jsonl) | 37 | 9 |
| PC-2068 | [#3843](https://github.com/OpenRSI-Foundation/physics-commons/issues/3843) | [JSONL](trace/PC-2068.jsonl) | 37 | 20 |
| PC-2851 | [#3811](https://github.com/OpenRSI-Foundation/physics-commons/issues/3811) | [JSONL](trace/PC-2851.jsonl) | 96 | 0 |
| PC-4490 | [#3812](https://github.com/OpenRSI-Foundation/physics-commons/issues/3812) | [JSONL](trace/PC-4490.jsonl) | 66 | 0 |
| PC-5039 | [#3979](https://github.com/OpenRSI-Foundation/physics-commons/issues/3979) | [JSONL](trace/PC-5039.jsonl) | 36 | 0 |
| PC-5905 | [#3946](https://github.com/OpenRSI-Foundation/physics-commons/issues/3946) | [JSONL](trace/PC-5905.jsonl) | 34 | 0 |
| PC-6306 | [#3846](https://github.com/OpenRSI-Foundation/physics-commons/issues/3846) | [JSONL](trace/PC-6306.jsonl) | 38 | 9 |
| PC-6308 | [#3980](https://github.com/OpenRSI-Foundation/physics-commons/issues/3980) | [JSONL](trace/PC-6308.jsonl) | 51 | 0 |
| PC-6320 | [#3844](https://github.com/OpenRSI-Foundation/physics-commons/issues/3844) | [JSONL](trace/PC-6320.jsonl) | 46 | 0 |
| PC-6775 | [#3809](https://github.com/OpenRSI-Foundation/physics-commons/issues/3809) | [JSONL](trace/PC-6775.jsonl) | 108 | 13 |
| PC-7557 | [#3841](https://github.com/OpenRSI-Foundation/physics-commons/issues/3841) | [JSONL](trace/PC-7557.jsonl) | 38 | 0 |
| PC-7908 | [#3972](https://github.com/OpenRSI-Foundation/physics-commons/issues/3972) | [JSONL](trace/PC-7908.jsonl) | 52 | 0 |
| PC-8491 | [#3926](https://github.com/OpenRSI-Foundation/physics-commons/issues/3926) | [JSONL](trace/PC-8491.jsonl) | 34 | 0 |
| PC-8502 | [#3936](https://github.com/OpenRSI-Foundation/physics-commons/issues/3936) | [JSONL](trace/PC-8502.jsonl) | 33 | 0 |
| PC-8644 | [#3934](https://github.com/OpenRSI-Foundation/physics-commons/issues/3934) | [JSONL](trace/PC-8644.jsonl) | 48 | 0 |
| PC-8649 | [#3927](https://github.com/OpenRSI-Foundation/physics-commons/issues/3927) | [JSONL](trace/PC-8649.jsonl) | 50 | 0 |
| PC-9149 | [#3845](https://github.com/OpenRSI-Foundation/physics-commons/issues/3845) | [JSONL](trace/PC-9149.jsonl) | 63 | 0 |
| PC-9742 | [#3973](https://github.com/OpenRSI-Foundation/physics-commons/issues/3973) | [JSONL](trace/PC-9742.jsonl) | 47 | 0 |
| PC-11297 | [#3847](https://github.com/OpenRSI-Foundation/physics-commons/issues/3847) | [JSONL](trace/PC-11297.jsonl) | 66 | 0 |
| PC-11709 | [#3947](https://github.com/OpenRSI-Foundation/physics-commons/issues/3947) | [JSONL](trace/PC-11709.jsonl) | 43 | 0 |
| PC-11761 | [#3842](https://github.com/OpenRSI-Foundation/physics-commons/issues/3842) | [JSONL](trace/PC-11761.jsonl) | 41 | 0 |
| PC-11958 | [#3955](https://github.com/OpenRSI-Foundation/physics-commons/issues/3955) | [JSONL](trace/PC-11958.jsonl) | 68 | 26 |
| PC-14482 | [#3937](https://github.com/OpenRSI-Foundation/physics-commons/issues/3937) | [JSONL](trace/PC-14482.jsonl) | 40 | 0 |
| PC-14509 | [#3982](https://github.com/OpenRSI-Foundation/physics-commons/issues/3982) | [JSONL](trace/PC-14509.jsonl) | 56 | 0 |
| PC-14713 | [#3976](https://github.com/OpenRSI-Foundation/physics-commons/issues/3976) | [JSONL](trace/PC-14713.jsonl) | 52 | 0 |
| PC-90334 | [#3974](https://github.com/OpenRSI-Foundation/physics-commons/issues/3974) | [JSONL](trace/PC-90334.jsonl) | 54 | 0 |
