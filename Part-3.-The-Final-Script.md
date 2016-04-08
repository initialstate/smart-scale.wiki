Assuming you ran the "git clone https://github.com/InitialState/smart-scale.git " command in Part 2, the final script that puts everything together is called smartscale.py in your ~/smart-scale directory. (_https://github.com/InitialState/smart-scale/blob/master/smartscale.py_)

A few settings need to be set in the script before you can run it. Open up smartscale.py in your favorite text editor such as nano.

```
$ cd ~
$ cd smart-scale
$ nano smartscale.py
```

Near the top of this file, there is a User Settings section. 

```python
# --------- User Settings ---------
BUCKET_NAME = ":apple: My Weight History"
BUCKET_KEY = "weight11"
ACCESS_KEY = "PLACE YOUR INITIAL STATE ACCESS KEY HERE"
METRIC_UNITS = False
WEIGHT_SAMPLES = 500
THROWAWAY_SAMPLES = 100
WEIGHT_HISTORY = 7
# ---------------------------------
```

[<< Part 3: Initial State](Part-3.-Initial-State) - [Part 3: Dashboard >>](Part-3.-Dashboard)