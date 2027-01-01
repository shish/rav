Install:
```
mkdir data
echo "Some secret thing" > data/secret.txt
uv run flask --app rav2 init-db
```

Run:
```
uv run flask --app rav2 --debug run
```

Test:
```
uv run pytest
```
