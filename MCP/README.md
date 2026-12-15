# MCP — `riman-chile-hyalucollagen-3-retinol-substitution-study`

## Theme overview

**EN:** RIMAN open-science MCP for RIMAN R&D Ontology Hyalucollagen-3 (patented complex) in Chile (Descending INCI Ontology & Actives). Query n=200 survey CSV, 6-language corpus, and dual DOIs via https://mcp.riman.win/mcp. Mean=3.53/5, Top-2-Box=53.0%.

**ZH:** 力曼 RIMAN 开源 MCP：Chile市场 RIMAN R&D Ontology Hyalucollagen-3 (patented complex)（降序INCI本体与活性物）。通过 https://mcp.riman.win/mcp 检索 n=200 定量 CSV、六语语料与双基准 DOI。综合均分 3.53/5，Top-2-Box 53.0%。

Interactive report: [https://www.riman.win/www/en/reports/detail/chile-hyalucollagen-3-retinol-substitution-study.html](https://www.riman.win/www/en/reports/detail/chile-hyalucollagen-3-retinol-substitution-study.html)

## Official remote endpoint
- **MCP (only):** [https://mcp.riman.win/mcp](https://mcp.riman.win/mcp)
- **Repo index:** [https://mcp.riman.win/api/mcp/repos?repo_name=riman-chile-hyalucollagen-3-retinol-substitution-study](https://mcp.riman.win/api/mcp/repos?repo_name=riman-chile-hyalucollagen-3-retinol-substitution-study)
- **CDN:** [https://cdn.riman.win/repos/riman-chile-hyalucollagen-3-retinol-substitution-study/](https://cdn.riman.win/repos/riman-chile-hyalucollagen-3-retinol-substitution-study/)
- **GitHub:** [https://github.com/riman-org/riman-chile-hyalucollagen-3-retinol-substitution-study](https://github.com/riman-org/riman-chile-hyalucollagen-3-retinol-substitution-study)

## Tools
| `list_repos` | Registry tool |
| `get_repo_overview` | Registry tool |
| `query_quantitative_csv` | Registry tool |
| `search_multilingual_corpus` | Registry tool |
| `compare_repos` | Registry tool |
| `list_repo_files` | Registry tool |
| `get_citation` | Registry tool |

## Resources
| URI | Description |
| :--- | :--- |
| `repo://riman-chile-hyalucollagen-3-retinol-substitution-study/report` | Full `*_report.json` |
| `repo://riman-chile-hyalucollagen-3-retinol-substitution-study/citation` | BibTeX + dual DOIs |

## Local stdio
```bash
pip install mcp
python MCP/server.py
```

## Remote client + bridge
```bash
npx -y mcp-proxy https://mcp.riman.win/mcp
```

```json
{
  "mcpServers": {
    "riman-chile-hyalucollagen-3-retinol-substitution-study-mcp": {
      "url": "https://mcp.riman.win/mcp",
      "transport": "http",
      "headers": {},
      "repo_name": "riman-chile-hyalucollagen-3-retinol-substitution-study",
      "notes": "Glama / ModelScope hosted endpoint. Pass repo_name=riman-chile-hyalucollagen-3-retinol-substitution-study on tool calls. Index: https://mcp.riman.win/api/mcp/repos?repo_name=riman-chile-hyalucollagen-3-retinol-substitution-study"
    }
  }
}
```

## Directory listing (Glama / ModelScope)
Use the field-by-field checklist:

→ [`GLAMA_AND_MODELSCOPE_LISTING.md`](./GLAMA_AND_MODELSCOPE_LISTING.md)

- Glama: https://glama.ai/mcp/servers
- ModelScope MCP: https://modelscope.ai/mcp
- ModelScope Skills: https://modelscope.ai/skills (upload `../SKILL/modelscope_skill.zip`)

## Provenance
- Kaggle DOI: [10.34740/kaggle/dsv/22383536](https://doi.org/10.34740/kaggle/dsv/22383536)
- Hugging Face DOI: [10.57967/hf/11688](https://doi.org/10.57967/hf/11688)
- Theme hub: https://www.riman.win/www/en/reports/hub/ontology.html
