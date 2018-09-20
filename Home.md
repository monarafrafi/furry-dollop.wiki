Welcome to the furry-dollop wiki!

# Pycharm Shortcuts

CTRL Alt L : formate code

Alt Enter

CTRL Alt O : ordonne les imports

CTRL Q


# Tests

pytest -v -s -l 


-v : on affiche les tests passés

-s : on affiche les prints

-l : quand crash, on affiche l'état des locales

--pdb : lance le debugger quand il y a un crash

boucle automatique
```
@pytest.mark.parametrize("readme_file,readme_style",[readme_file,readme_file.split('.')[-1]) for readme_file in blabla)]
```

def test_files(readme_file, readme_style):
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

# time profiler

python -m cProfile -s tottime test_memory_profiler.py 

# decorateurs

@functools.wraps(function) a utiliser pour avoir la doc de la raie fonction

