Welcome to the furry-dollop wiki!

# Code Coverage

coverage run --source=facture ./test_factures.py

coverage report

coverage html

firefox htmlcov/index.html

# memory_profiler

do NOT import memory_profiler in the code , run it explicitely as python module : 
python -m memory_profiler test_memory_profiler.py

To display nicely : 
``` python
python -m memory_profiler test_memory_profiler.py 
mprof run test_memory_profiler.py 
mprof plot
```

