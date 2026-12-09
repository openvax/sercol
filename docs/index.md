# sercol

!!! warning "Retired / Unmaintained"
    `sercol` is no longer actively developed and its repository is archived.
    [varcode](https://github.com/openvax/varcode) (`>=14.6.0`) maintains `Collection`
    internally in `varcode.collection`, and [mhctools](https://github.com/openvax/mhctools)
    (`>=4.14.6`) no longer depends on `sercol`.

sercol provides `Collection`, a sequence that filters and groups while keeping
its collection type and source metadata, and saves to JSON through
[serializable](https://github.com/openvax/serializable). It was previously the
base class for [varcode](https://github.com/openvax/varcode)'s
`VariantCollection` and `EffectCollection` (prior to `varcode 14.6.0`) and
[mhctools](https://github.com/openvax/mhctools)' `BindingPredictionCollection`
(prior to `mhctools 4.14.6`).

## Install

```sh
python -m pip install sercol
```

Python 3.11 or later is required; pip installs serializable and pandas 3.

## Filter and group values

```python
from sercol import Collection

values = Collection([5, 2, 3, 2])
selected = values.filter(lambda value: value >= 3)
groups = values.groupby(lambda value: value % 2)
print(list(selected))
print({key: list(group) for key, group in groups.items()})
```

```text
[5, 3]
{1: [5, 3], 0: [2, 2]}
```

`filter()` returns a collection; `groupby()` returns a dictionary of
collections. Both keep the original collection class and its `distinct`,
`sort_key` and `sources`. The original collection is unchanged.

## Save and reload

Continuing with `values` above:

```python
restored = Collection.from_json(values.to_json())
print(list(restored))
print(restored == values)
```

```text
[5, 2, 3, 2]
True
```

Serialization uses [serializable](https://github.com/openvax/serializable).
Elements and constructor state must be supported by that format. A `sort_key`
must be a function defined at the top level of a module, so that it can be
imported when reconstructing the collection; `to_json()` raises `ValueError`
for a lambda or a function defined inside another function.

See [select, order and track values](guides/collections.md) for thresholds,
multiple grouping keys and source metadata. The [API reference](reference.md)
lists all collection operations.
