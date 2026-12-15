# AideReady US Home Care In-Service Training Requirements Dataset

[Download the December 15, 2026 comparison](https://github.com/baineh/aideready-home-care-training-requirements/releases/download/v2026.12.15.2/requirements.json) or [read the state guides](https://aideready.care/requirements).

This snapshot compares training at hire and annual in-service requirements across all 50 states and Washington, D.C. Each row identifies the home care program it covers. Use the state guide and official sources to check which rules apply to your staff.

## Read the data

The `states` array contains 51 rows. Each row uses these fields.

| Field | What it means |
| --- | --- |
| `state`, `name` | Two-letter code and jurisdiction name |
| `program` | Program or provider type covered by the comparison |
| `atHire` | Initial training or orientation for the named program |
| `perYear` | Annual hours, topics, or training schedule |
| `url` | AideReady’s state guide |
| `officialSources` | Links to official publications for the jurisdiction |

For example, to see Missouri’s entry, run `jq '.states[] | select(.state == "MO")' requirements.json`.

## How we compare programs

We use the same figures and qualifications as the state comparison table. We keep the figures as text because some programs set training by topic, role, or time period. If a row directs you to the guide, check the program there before you use an hour count.

The table links to 142 distinct official URLs. The national counts describe the research behind the guides. Of 326 state citation entries, AideReady checked 273 against official text and 53 against a mirror or secondary source. Several entries may cite the same document. The counts exclude federal citations.

## Cite this version

AideReady. *AideReady US Home Care In-Service Training Requirements Dataset*. December 15, 2026. [Version 2026.12.15.2](https://github.com/baineh/aideready-home-care-training-requirements/releases/tag/v2026.12.15.2). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

When you share the data, credit AideReady, link to the source and license, and describe any changes. See [the license](LICENSE.md) for details. To report a correction, email [AideReady support](mailto:support@aideready.care) with the state, program, and source.

## Verify the download

To check the public downloads, save both files and the release's `SHA256SUMS` in one folder and run `shasum -a 256 -c SHA256SUMS`. Inside the ZIP, a separate checksum file covers the dataset and documentation.
