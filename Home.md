Welcome to the hoj-judge wiki!

# ⇒ [[Draft]]

Some notes that will be merged to README in the foreseeable future.

# ⇒ [[Building nsjail]]

Introducing the specialized `nsjail` for this judge and how to set it up.

# Usage of this package

```bash
cp config/config.toml{.example,}
# ... configure DB settings ...
scripts/gen-protos.sh
python3 -m hoj_judge
```
