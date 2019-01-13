# Process flow in DB SW
will be added....

```sequence
Frontend->Backend:get or post
Backend->Redis:get
Redis->Redis:get model
Redis-->MySQL:get model (When data is not found on Redis)
Redis-->Backend:mohdel
Backend-->Frontend:json
Frontend->Frontend:build DOM
```

### Get output file list
DB SW looks for files by output directory after the YARR scan and YARR analysis finishes.