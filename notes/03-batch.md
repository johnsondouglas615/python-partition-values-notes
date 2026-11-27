# Ordered batch processing for Partition values by a threshold

`batch.py` accepts an outer JSON array containing separate inputs. This is an extra level of nesting when `solve` itself accepts a list. It produces one result envelope per item, preserving input order and zero-based position.

```sh
python3 batch.py < samples/batch.json
```

The batch covers these three input/output pairs:

## Case 1

Input:
```json
{
  "items": [
    3,
    1,
    5,
    3
  ],
  "threshold": 3
}
```

Result:
```json
{
  "low": [
    1
  ],
  "high": [
    3,
    5,
    3
  ]
}
```

## Case 2

Input:
```json
{
  "items": [],
  "threshold": 0
}
```

Result:
```json
{
  "low": [],
  "high": []
}
```

## Case 3

Input:
```json
{
  "items": [
    -2,
    0,
    2
  ],
  "threshold": 0
}
```

Result:
```json
{
  "low": [
    -2
  ],
  "high": [
    0,
    2
  ]
}
```

## Partial failures

Each successful item has `ok: true` and `result`. A failed item has `ok: false` and an exception type; later items still run. Exit status 1 means at least one item failed, while status 2 means the batch envelope itself was invalid. An empty outer array is a valid empty batch.

Both output lists retain input order. The threshold belongs to the high partition because the comparison is greater-than-or-equal.

The implementation processes sequentially, avoiding shared-state concurrency and keeping output order predictable. Input is limited to one MiB and 1000 items; this version materializes all results in memory. The next lesson removes that whole-batch memory requirement with line-oriented processing.
