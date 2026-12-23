<!-- lawwatch: written from data/checks by the check trail; edit the records, not this page -->

# Monitoring: what is read and what came of it

[Latviešu valoda](README.md)

How global-law monitors every country: [global-law monitoring/](https://github.com/lexifina/global-law/tree/main/monitoring). This page is the same for Latvia only: every time an official source is read, when, and what came of it (acts added, changed and removed). The machine-readable form is [data/checks/](../data/checks/) (JSON Lines, schema `lexifina-check/1`), in `git log` as `Kind: check` commits, and month by month in [checks/](checks/).

**Last check:** 2026-12-23 05:09 UTC, EU Publications Office (Latvia's measures transposing EU directives): 1 addresses read; 0 added, 0 changed, 0 removed; no change; 21 not published, 0 of them with no reason. Flags: `publish-lag`.

## Sources

| Source | Folders | How often | Last successful check | Last result | State |
| --- | --- | --- | --- | --- | --- |
| [likumi.lv (Latvijas Vēstnesis): consolidated laws](https://likumi.lv/ta/veids/saeima/likumi) | `likumi/`, `satversme/` | daily | 2026-12-23 05:09 UTC | changes found | watched: likumi.lv has no open data, API or ELI list, and robots.txt closes its RSS feeds; lists only, no texts. This repository read the texts on likumi.lv (earlier through Internet Archive captures, see REPRODUCE.md) |
| [data.gov.lv: the Saeima's sittings (votes, agendas, debates)](https://data.gov.lv/dati/lv/dataset/saeimas-sedes) | `saeima/` | daily | 2026-12-23 05:09 UTC | changes found, flagged | watched: parliamentary records, not law text; CC0 |
| [EU Publications Office (Latvia's measures transposing EU directives)](https://publications.europa.eu/webapi/rdf/sparql) | `eu-nim/` | daily | 2026-12-23 05:09 UTC | no change | watched: records of the measures only; their texts are on likumi.lv |
| [Latvijas Vēstnesis, the official gazette (normative acts 1993-1998)](https://www.vestnesis.lv) | `vestnesis/` | — | — | — | closed source: the normative acts published 1993-1998, a finished set: past issues do not change; new laws' publication is followed through likumi.lv (same publisher) |

## The last 30 days

| Started (UTC) | Source | Read | Added | Changed | Removed | Not published (no reason) | Result | Commits |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| [2026-12-23 05:09](checks/2026-12.md#lv-eu-nim-20261223t050951z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-23 05:09](checks/2026-12.md#lv-saeima-data-20261223t050945z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-23 05:01](checks/2026-12.md#lv-likumi-20261223t050137z) | likumi | 304 | 0 | 9 | 0 | 10 (0) | changes found `verify-differ` | — |
| [2026-12-22 05:09](checks/2026-12.md#lv-eu-nim-20261222t050954z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-22 05:09](checks/2026-12.md#lv-saeima-data-20261222t050948z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-22 05:01](checks/2026-12.md#lv-likumi-20261222t050137z) | likumi | 303 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-21 05:09](checks/2026-12.md#lv-eu-nim-20261221t050954z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-21 05:09](checks/2026-12.md#lv-saeima-data-20261221t050947z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-21 05:01](checks/2026-12.md#lv-likumi-20261221t050136z) | likumi | 304 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-20 05:09](checks/2026-12.md#lv-eu-nim-20261220t050947z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-20 05:09](checks/2026-12.md#lv-saeima-data-20261220t050942z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-20 05:01](checks/2026-12.md#lv-likumi-20261220t050138z) | likumi | 304 | 0 | 0 | 0 | 10 (0) | no change | — |
| [2026-12-19 05:11](checks/2026-12.md#lv-eu-nim-20261219t051108z) | eu-nim | 1 | 0 | 15 | 0 | 21 (0) | changes found `publish-lag` | — |
| [2026-12-19 05:10](checks/2026-12.md#lv-saeima-data-20261219t051002z) | saeima-data | 7 | 2 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | [472](https://github.com/lexifina/latvia-law/compare/45f881df2665...9c113cd632eb) |
| [2026-12-19 05:01](checks/2026-12.md#lv-likumi-20261219t050139z) | likumi | 304 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-18 05:09](checks/2026-12.md#lv-eu-nim-20261218t050956z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-18 05:09](checks/2026-12.md#lv-saeima-data-20261218t050944z) | saeima-data | 2 | 1 | 0 | 0 | 2 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-18 05:01](checks/2026-12.md#lv-likumi-20261218t050138z) | likumi | 305 | 0 | 1 | 0 | 10 (0) | changes found | — |
| [2026-12-17 05:09](checks/2026-12.md#lv-eu-nim-20261217t050946z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-17 05:09](checks/2026-12.md#lv-saeima-data-20261217t050940z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-17 05:01](checks/2026-12.md#lv-likumi-20261217t050140z) | likumi | 302 | 0 | 0 | 0 | 10 (0) | no change | — |
| [2026-12-16 05:09](checks/2026-12.md#lv-eu-nim-20261216t050945z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-16 05:09](checks/2026-12.md#lv-saeima-data-20261216t050939z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-16 05:01](checks/2026-12.md#lv-likumi-20261216t050138z) | likumi | 303 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-15 05:09](checks/2026-12.md#lv-eu-nim-20261215t050943z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-15 05:09](checks/2026-12.md#lv-saeima-data-20261215t050937z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-15 05:01](checks/2026-12.md#lv-likumi-20261215t050138z) | likumi | 304 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-14 05:09](checks/2026-12.md#lv-eu-nim-20261214t050947z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-14 05:09](checks/2026-12.md#lv-saeima-data-20261214t050941z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-14 05:01](checks/2026-12.md#lv-likumi-20261214t050138z) | likumi | 303 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-13 05:09](checks/2026-12.md#lv-eu-nim-20261213t050947z) | eu-nim | 1 | 0 | 0 | 0 | 21 (0) | no change `publish-lag` | — |
| [2026-12-13 05:09](checks/2026-12.md#lv-saeima-data-20261213t050941z) | saeima-data | 1 | 0 | 0 | 0 | 1 (1) | changes found, flagged `unexplained-gap` | — |
| [2026-12-13 05:01](checks/2026-12.md#lv-likumi-20261213t050139z) | likumi | 304 | 0 | 0 | 0 | 10 (0) | no change | — |
| [2026-12-12 05:10](checks/2026-12.md#lv-eu-nim-20261212t051009z) | eu-nim | 1 | 15 | 0 | 0 | 21 (0) | changes found `publish-lag` | — |
| [2026-12-12 05:09](checks/2026-12.md#lv-saeima-data-20261212t050936z) | saeima-data | 8 | 3 | 0 | 0 | 1 (0) | changes found | [18](https://github.com/lexifina/latvia-law/compare/d551166bf68d...461a19101ae7) |
| [2026-12-12 05:01](checks/2026-12.md#lv-likumi-20261212t050139z) | likumi | 302 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-11 05:10](checks/2026-12.md#lv-eu-nim-20261211t051018z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-11 05:10](checks/2026-12.md#lv-saeima-data-20261211t051001z) | saeima-data | 4 | 0 | 0 | 0 | 1 (0) | no change | — |
| [2026-12-11 05:01](checks/2026-12.md#lv-likumi-20261211t050140z) | likumi | 305 | 0 | 0 | 0 | 10 (0) | no change | — |
| [2026-12-10 05:10](checks/2026-12.md#lv-eu-nim-20261210t051007z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-10 05:09](checks/2026-12.md#lv-saeima-data-20261210t050952z) | saeima-data | 4 | 0 | 0 | 0 | 1 (0) | no change | — |
| [2026-12-10 05:01](checks/2026-12.md#lv-likumi-20261210t050141z) | likumi | 305 | 0 | 0 | 0 | 10 (0) | no change | — |
| [2026-12-09 15:08](checks/2026-12.md#lv-eu-nim-20261209t150846z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-09 15:06](checks/2026-12.md#lv-saeima-data-20261209t150638z) | saeima-data | 4 | 0 | 0 | 0 | 1 (0) | no change | — |
| [2026-12-09 14:57](checks/2026-12.md#lv-likumi-20261209t145741z) | likumi | 304 | 0 | 1 | 1 | 10 (0) | changes found `verify-differ` | [1](https://github.com/lexifina/latvia-law/compare/4c923e58b13b...7440ba38ed4d) |
| [2026-12-08 05:10](checks/2026-12.md#lv-eu-nim-20261208t051004z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-08 05:09](checks/2026-12.md#lv-saeima-data-20261208t050948z) | saeima-data | 4 | 0 | 0 | 0 | 1 (0) | no change | — |
| [2026-12-08 05:01](checks/2026-12.md#lv-likumi-20261208t050142z) | likumi | 302 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-07 08:01](checks/2026-12.md#lv-eu-nim-20261207t080134z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-07 05:10](checks/2026-12.md#lv-eu-nim-20261207t051038z) | eu-nim | 4 | 0 | 0 | 0 | 0 (0) | the source did not answer | — |
| [2026-12-07 05:10](checks/2026-12.md#lv-saeima-data-20261207t051025z) | saeima-data | 4 | 0 | 0 | 0 | 1 (0) | no change | — |
| [2026-12-07 05:01](checks/2026-12.md#lv-likumi-20261207t050144z) | likumi | 302 | 0 | 0 | 0 | 10 (0) | changes found `verify-differ` | [2](https://github.com/lexifina/latvia-law/compare/58d42e41daf0...8fc67bb4d9be) |
| [2026-12-06 05:16](checks/2026-12.md#lv-eu-nim-20261206t051635z) | eu-nim | 3 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-06 05:16](checks/2026-12.md#lv-saeima-data-20261206t051618z) | saeima-data | 4 | 0 | 0 | 0 | 1 (0) | no change | — |
| [2026-12-06 05:03](checks/2026-12.md#lv-likumi-20261206t050356z) | likumi | 306 | 0 | 0 | 0 | 10 (0) | changes found `verify-differ` | [2](https://github.com/lexifina/latvia-law/compare/f24a8c9e398e...0140895ef269) |
| [2026-12-05 05:11](checks/2026-12.md#lv-eu-nim-20261205t051126z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-05 05:11](checks/2026-12.md#lv-saeima-data-20261205t051111z) | saeima-data | 4 | 3 | 0 | 0 | 1 (0) | changes found | — |
| [2026-12-05 05:01](checks/2026-12.md#lv-likumi-20261205t050141z) | likumi | 302 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-04 05:10](checks/2026-12.md#lv-eu-nim-20261204t051037z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-04 05:09](checks/2026-12.md#lv-saeima-data-20261204t050941z) | saeima-data | 18 | 9 | 0 | 0 | 0 (0) | changes found | [235](https://github.com/lexifina/latvia-law/compare/f4f46da2eabc...7454f96a43b9) |
| [2026-12-04 05:01](checks/2026-12.md#lv-likumi-20261204t050139z) | likumi | 303 | 0 | 0 | 0 | 10 (0) | no change | — |
| [2026-12-03 05:11](checks/2026-12.md#lv-eu-nim-20261203t051114z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-03 05:11](checks/2026-12.md#lv-saeima-data-20261203t051108z) | saeima-data | 1 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-03 05:01](checks/2026-12.md#lv-likumi-20261203t050140z) | likumi | 306 | 0 | 0 | 0 | 10 (0) | changes found `audit-disagrees` | [3](https://github.com/lexifina/latvia-law/compare/47f1d61fd577...302b1a373bbf) |
| [2026-12-02 05:09](checks/2026-12.md#lv-eu-nim-20261202t050947z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-02 05:09](checks/2026-12.md#lv-saeima-data-20261202t050941z) | saeima-data | 1 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-02 05:01](checks/2026-12.md#lv-likumi-20261202t050138z) | likumi | 302 | 0 | 0 | 0 | 10 (0) | no change `verify-differ` | — |
| [2026-12-01 05:10](checks/2026-12.md#lv-eu-nim-20261201t051013z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-12-01 05:10](checks/2026-12.md#lv-saeima-data-20261201t051006z) | saeima-data | 1 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-01 05:01](checks/2026-12.md#lv-likumi-20261201t050138z) | likumi | 303 | 0 | 0 | 0 | 10 (0) | changes found `verify-differ` | [3](https://github.com/lexifina/latvia-law/compare/09ed18ddf7d9...1d82becdad3a) |
| [2026-11-30 05:09](checks/2026-11.md#lv-eu-nim-20261130t050954z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-11-30 05:09](checks/2026-11.md#lv-saeima-data-20261130t050948z) | saeima-data | 1 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-30 05:01](checks/2026-11.md#lv-likumi-20261130t050137z) | likumi | 302 | 0 | 0 | 0 | 9 (0) | no change `verify-differ` | — |
| [2026-11-29 05:09](checks/2026-11.md#lv-eu-nim-20261129t050949z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-11-29 05:09](checks/2026-11.md#lv-saeima-data-20261129t050942z) | saeima-data | 1 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-29 05:01](checks/2026-11.md#lv-likumi-20261129t050136z) | likumi | 302 | 0 | 0 | 0 | 9 (0) | no change `audit-disagrees` | — |
| [2026-11-28 09:01](checks/2026-11.md#lv-eu-nim-20261128t090133z) | eu-nim | 1 | 0 | 1 | 0 | 6 (0) | changes found `publish-lag` | — |
| [2026-11-28 08:01](checks/2026-11.md#lv-eu-nim-20261128t080133z) | eu-nim | 0 | 0 | 0 | 0 | 0 (0) | the check failed | — |
| [2026-11-28 07:01](checks/2026-11.md#lv-eu-nim-20261128t070133z) | eu-nim | 0 | 0 | 0 | 0 | 0 (0) | the check failed | — |
| [2026-11-28 05:09](checks/2026-11.md#lv-eu-nim-20261128t050955z) | eu-nim | 4 | 0 | 0 | 0 | 0 (0) | the source did not answer | — |
| [2026-11-28 05:09](checks/2026-11.md#lv-saeima-data-20261128t050949z) | saeima-data | 1 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-28 05:01](checks/2026-11.md#lv-likumi-20261128t050135z) | likumi | 302 | 0 | 1 | 0 | 8 (0) | changes found `verify-differ` | [2](https://github.com/lexifina/latvia-law/compare/9bbb0f3fe3ff...ab2c730080a5) |
| [2026-11-27 05:10](checks/2026-11.md#lv-eu-nim-20261127t051033z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-11-27 05:09](checks/2026-11.md#lv-saeima-data-20261127t050942z) | saeima-data | 32 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-27 05:01](checks/2026-11.md#lv-likumi-20261127t050135z) | likumi | 300 | 0 | 0 | 0 | 8 (0) | no change `verify-differ` | — |
| [2026-11-26 05:19](checks/2026-11.md#lv-eu-nim-20261126t051954z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change `publish-lag` | — |
| [2026-11-26 05:10](checks/2026-11.md#lv-saeima-data-20261126t051030z) | saeima-data | 401 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-26 05:02](checks/2026-11.md#lv-likumi-20261126t050206z) | likumi | 301 | 0 | 0 | 0 | 8 (0) | no change | — |
| [2026-11-25 05:19](checks/2026-11.md#lv-eu-nim-20261125t051938z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change | — |
| [2026-11-25 05:10](checks/2026-11.md#lv-saeima-data-20261125t051041z) | saeima-data | 401 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-25 05:01](checks/2026-11.md#lv-likumi-20261125t050133z) | likumi | 305 | 0 | 0 | 0 | 7 (0) | changes found `verify-differ` | [5](https://github.com/lexifina/latvia-law/compare/b6b26a42565e...4fa6247cfaf5) |
| [2026-11-24 05:26](checks/2026-11.md#lv-eu-nim-20261124t052611z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change | — |
| [2026-11-24 05:16](checks/2026-11.md#lv-saeima-data-20261124t051657z) | saeima-data | 401 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-24 05:09](checks/2026-11.md#lv-likumi-20261124t050902z) | likumi | 298 | 0 | 0 | 0 | 6 (0) | no change `verify-differ` | — |
| [2026-11-23 22:08](checks/2026-11.md#lv-eu-nim-20261123t220831z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change | — |
| [2026-11-23 21:58](checks/2026-11.md#lv-saeima-data-20261123t215847z) | saeima-data | 401 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-23 21:50](checks/2026-11.md#lv-likumi-20261123t215024z) | likumi | 301 | 0 | 0 | 0 | 6 (0) | changes found | [2](https://github.com/lexifina/latvia-law/compare/f3e81c440e51...330b9abcaf93) |
| [2026-11-23 21:39](checks/2026-11.md#lv-eu-nim-20261123t213957z) | eu-nim | 1 | 0 | 0 | 0 | 6 (0) | no change | — |
| [2026-11-23 21:29](checks/2026-11.md#lv-saeima-data-20261123t212935z) | saeima-data | 413 | 0 | 0 | 0 | 0 (0) | changes found | [50](https://github.com/lexifina/latvia-law/compare/e280d36a9c3a...ff951f3370a1) |
| [2026-11-23 21:20](checks/2026-11.md#lv-likumi-20261123t212058z) | likumi | 301 | 0 | 0 | 0 | 6 (0) | changes found `verify-differ` | [9](https://github.com/lexifina/latvia-law/compare/df1688f89268...e280d36a9c3a) |

## Check it yourself

```
python tools/checktrail.py                      # the latest check of every source
python tools/checktrail.py --day 2026-11-23     # every check of a day
python tools/checktrail.py --act <id>           # when an act was seen and published
git log --grep='^Kind: check' --format='%ci %s'  # the checks in the history
```

Only the official publication has legal force; the texts here are copies for reading and searching.
