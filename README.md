# Slop-Level

A simple convention for declaring the degree of LLM involvement in software development

## Classifications (v1)

| Sloplevel | Reference | Description |
| :---: | :---: | :---: |
| [![SlopLevel 0](https://img.shields.io/badge/sloplevel_v1-0-brightgreen)][sl10] | [sloplevel/spec#10][sl10] | No LLM involvement whatsoever |
| [![SlopLevel 1](https://img.shields.io/badge/sloplevel_v1-1-yellowgreen)][sl11] | [sloplevel/spec#11][sl11] | Human-authored, LLM-assisted |
| [![SlopLevel 2](https://img.shields.io/badge/sloplevel_v1-2-yellow)][sl12] | [sloplevel/spec#12][sl12] | Human-LLM collaboration |
| [![SlopLevel 3](https://img.shields.io/badge/sloplevel_v1-3-orange)][sl13] | [sloplevel/spec#13][sl13] | LLM-authored, human-owned |
| [![SlopLevel 4](https://img.shields.io/badge/sloplevel_v1-4-red)][sl14] | [sloplevel/spec#14][sl14] | LLM-led, human-approved |
| [![SlopLevel 5](https://img.shields.io/badge/sloplevel_v1-5-blueviolet)][sl15] | [sloplevel/spec#15][sl15] | End-to-end LLM execution |

[sl10]: https://github.com/sloplevel/spec/pull/10
[sl11]: https://github.com/sloplevel/spec/pull/11
[sl12]: https://github.com/sloplevel/spec/pull/12
[sl13]: https://github.com/sloplevel/spec/pull/13
[sl14]: https://github.com/sloplevel/spec/pull/14
[sl15]: https://github.com/sloplevel/spec/pull/15

See [SPEC.md](SPEC.md) for detailed specification criteria and definitions.<br>
See [USAGE.md](USAGE.md) for ready-to-copy references and badges.

## Motivation

Over the past few years, rapid advances in the capabilities of large language models (LLMs) have led to their increasingly widespread adoption in software development. Their role, however, varies considerably, ranging from occasional assistance with individual tasks to the autonomous execution of entire projects.

Slop-Level aims to establish a simple, shared vocabulary for describing the extent of LLM involvement in software development. Through self-declaration, developers can communicate their degree of authorship, understanding, and oversight of the work in question.

_Note that the classifications describe how a piece of work was produced and make no judgment about its quality._
