# Log Parser

Parse and analyze log files with SQL-like queries.

## Installation

```bash
npm install -g log-parser
```

## CLI Usage

```bash
# Parse Nginx access log
logparse nginx /var/log/nginx/access.log

# Query with SQL
logparse query "SELECT status, COUNT(*) FROM nginx GROUP BY status"

# Filter by date
logparse nginx access.log --from "2026-01-01" --to "2026-01-31"

# Export to JSON
logparse nginx access.log --output results.json
```

## Supported Formats

- Nginx access/error logs
- Apache access/error logs
- JSON logs
- Custom formats

## Programmatic API

```typescript
import { LogParser, query } from 'log-parser';

const parser = new LogParser({
  format: 'nginx',
  // or custom format
  pattern: '$remote_addr - $time_local "$request" $status',
});

const entries = await parser.parse('/var/log/nginx/access.log');

// Query
const results = query(entries, `
  SELECT 
    status,
    COUNT(*) as count,
    AVG(response_time) as avg_time
  FROM logs
  WHERE status >= 400
  GROUP BY status
  ORDER BY count DESC
`);
```

## License

MIT