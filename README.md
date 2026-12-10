# LinkedIn MCP Server

Model Context Protocol (MCP) server for interacting with LinkedIn through a local authenticated browser session (Patchright / Chromium + FastMCP).

> Fork of [stickerdaniel/linkedin-mcp-server](https://github.com/stickerdaniel/linkedin-mcp-server), including additional `create_post` and `comment_on_post` tools. Not affiliated with LinkedIn or Microsoft.

## Available Tools

### Profiles & Network
| Tool | Description |
|------|-------------|
| `get_my_profile` | Read your own LinkedIn profile sections. |
| `get_person_profile` | Read profile sections (experience, education, skills, projects, volunteering, posts). |
| `search_people` | Search people by keyword, location URN, connection degree, company URN, or mutual connections. |
| `connect_with_person` | Send a connection request (with optional note) or accept an incoming one. |
| `get_sidebar_profiles` | Extract recommended profile links from profile sidebar sections. |

### Messaging
| Tool | Description |
|------|-------------|
| `get_inbox` | List recent inbox conversations. |
| `get_conversation` | Read messages from a conversation by username or thread ID. |
| `search_conversations` | Search inbox threads by keyword. |
| `send_message` | Send a new message to a profile (requires `confirm_send=True`). |
| `reply_to_conversation` | Reply inside an existing thread or InMail (requires `confirm_send=True`). |
| `archive_conversation` | Archive a conversation by thread ID. |

### Companies
| Tool | Description |
|------|-------------|
| `search_companies` | Search companies by keyword. |
| `get_company_profile` | Read company details, with optional posts and open jobs sections. |
| `get_company_posts` | Read recent posts from a company's feed. |
| `get_company_employees` | Find company employees, optionally filtered by name, title, or skill. |

### Jobs & Easy Apply
| Tool | Description |
|------|-------------|
| `search_jobs` | Search job postings by keyword, location, recency, and work type. |
| `get_job_details` | Read a job posting's description, requirements, and company details. |
| `get_saved_jobs` | List your saved job postings. |
| `save_job` | Save a job posting. |
| `dismiss_job` | Dismiss a job posting from search results. |
| `get_job_apply_url` | Check whether a job uses Easy Apply or an external application link. |
| `get_easy_apply_form` | Inspect Easy Apply form fields and prefilled values without submitting. |
| `submit_easy_apply` | Fill and submit an Easy Apply form (requires `confirm_submit=True`). |

### Feed & Posts
| Tool | Description |
|------|-------------|
| `get_feed` | Read recent posts from your home feed. |
| `search_posts` | Search posts globally by keyword, recency, or content type. |
| `create_post` | Compose and optionally publish a text or image post via `/sharing/compose` (`confirm_post=True`, optional `image_path`). |
| `comment_on_post` | Add a comment to a LinkedIn post by URL or URN (requires `confirm_comment=True`). |

### Session
| Tool | Description |
|------|-------------|
| `get_session_status` | Check saved login and browser state without opening a browser. |
| `close_session` | Close the shared browser session without deleting the saved profile. |

---

## Setup & Usage

Requires Python `>=3.12.4,<3.16` and [uv](https://docs.astral.sh/uv/).

```bash
git clone git@github.com:notNilton/linkedin-mcp-server.git
cd linkedin-mcp-server
uv sync
```

### Authentication

Authenticate once to save a persistent Chromium profile at `~/.linkedin-mcp/profile`:

```bash
# Interactive browser login
uv run mcp-server-linkedin --login

# Or import an existing session from a local Chromium-based browser
uv run mcp-server-linkedin --import-from-browser

# Verify session status
uv run mcp-server-linkedin --status
```

### Running the Server

```bash
# Default stdio transport (for MCP clients)
uv run mcp-server-linkedin

# Streamable HTTP transport (default: http://127.0.0.1:8000/mcp)
uv run mcp-server-linkedin --transport streamable-http
```

Example MCP client configuration (`mcpServers`):

```json
{
  "mcpServers": {
    "linkedin": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/linkedin-mcp-server", "mcp-server-linkedin"]
    }
  }
}
```

---

## Development

```bash
# Run unit tests
uv run pytest -q -n auto tests/test_create_post.py tests/test_server.py tests/test_tools.py

# Lint and type-check
uv run ruff check linkedin_mcp_server tests
uv run ty check linkedin_mcp_server
```

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
