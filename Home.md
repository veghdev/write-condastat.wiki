# Tutorial

write-condastat makes it easy to collect, filter and save conda statistics to csv files.

Visit our [documentation](https://veghdev.github.io/write-condastat/) site for code reference.

## Initilaize a new WriteCondaStat class

In these examples we initilaize a `WriteCondaStat` class in order to collect statistics about `pandas` conda package.

Parameters:
 - `package_name`: name of the target conda package
 - `outdir`: path of the directory where the gathered data will be saved into csv files

#### Example - Initilaize without `outdir`

Because `outdir` is `None` the gathered statistics will be only printed to the console.

```python
from writecondastat import WriteCondaStat

write_condastat = WritePypiStat("pandas")
```

#### Example - Initilaize with `outdir`

Because `outdir` is not `None` the gathered statistics will be saved into csv files too.

```python
from writecondastat import WriteCondaStat

write_condastat = WriteCondaStat("pandas", "stats/pandas")
```

## Properties of the WriteCondaStat class

Properties:
 - `outdir`: path of the directory where the gathered data will be saved into csv files
 - `date_period`: grouping of the statistics
 - `write_package_name`: flag used to write the name of the package into a csv column
 - `merge_stored_data`: flag used to merge actual pypi statistics with previously stored
 - `fill_no_data`: flag used to create empty lines with 0 download when data is not available

#### Example - Change `outdir`

`outdir` can be changed or set at anytime.

```python
from writecondastat import WriteCondaStat

write_condastat = WriteCondaStat("pandas")

write_condastat.outdir = "stats/pandas"
```

#### Example - Change `date_period`

```python
from writecondastat import WriteCondaStat

write_condastat = WriteCondaStat("pandas")

write_condastat.date_period= "month"
```

#### Example - Change `write_package_name`

```python
from writecondastat import WriteCondaStat

write_condastat = WriteCondaStat("pandas")

write_condastat.write_package_name = True
```

#### Example - Change `merge_stored_data`

```python
from writecondastat import WriteCondaStat

write_condastat = WriteCondaStat("pandas")

write_condastat.merge_stored_data = False
```

#### Example - Change `fill_no_data`

```python
from writecondastat import WriteCondaStat

write_condastat = WriteCondaStat("pandas")

write_condastat.fill_no_data = False
```
