## Mapping: Flatfile to Snowflake (sanitized)

- Source: SFTP CSV
- Target: Snowflake table
- Steps:
  1. Use File Listener task
  2. Parameters: $$SourceFileName, $$LoadDate
  3. Expression transformations for trimming/formatting
  4. Incremental logic using control table
