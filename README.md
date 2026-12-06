# software-companies-berlin-cli

Python CLI and 50 row verified zero PII sample for **Software Development Companies in Berlin, Germany** (189 commercial records in the full SpecStream CSV dataset).

## Quick start

```bash
python3 cli.py --limit 10
python3 cli.py --search "inc"
python3 cli.py --live-search "software development companies"
```

## Full dataset

| Field | Value |
| :--- | :--- |
| Full row count | 189 commercial records |
| Columns | Business Name, Category, City, Region, Country, Website, Status, Confidence, Source |
| One time CSV price | $15 (or $49/mo Pro Pass) |
| Live dataset page | https://specstream.ai/data/global-business-lists/software-development-companies-in-berlin-germany |
| Markdown twin | https://specstream.ai/data/global-business-lists/software-development-companies-in-berlin-germany.md |
| Direct Stripe checkout | https://specstream.ai/v1/data/lists/checkout?page=%2Fdata%2Fglobal-business-lists%2Fsoftware-development-companies-in-berlin-germany&plan=list |
| Hosted MCP server | https://api.specstream.ai/mcp?tools=lists |

## License

MIT License. Sample rows contain public commercial business metadata only with zero personal contact data.
