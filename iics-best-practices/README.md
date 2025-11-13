# iics-best-practices

Sanitized patterns and recommendations for Informatica Intelligent Cloud Services:
- Parameterize connections & file names
- Avoid spaces in generated flat-file headers (use underscores)
- Use lookup caching for performance and incremental processing

Sample snippet: parameter in IICS expression
```
$$SourceFileName = REPLACE($$SourceFileName,' ','_')
```
