Notes to self:

# PEP 8 [guide](https://www.python.org/dev/peps/pep-0008/)
* classes like CapCase
* methods like lower_case

# ABCs and Interface notes
 * http://masnun.rocks/2017/04/15/interfaces-in-python-protocols-and-abcs/
 * https://www.godaddy.com/engineering/2018/12/20/python-metaclasses/
 * http://www.voidspace.org.uk/python/articles/duck_typing.shtml

# Strongly Typed in Python3.6
 * https://medium.com/@ageitgey/learn-how-to-use-static-type-checking-in-python-3-6-in-10-minutes-12c86d72677b
 * https://realpython.com/python-type-checking/

# Packages
 * https://chrisyeh96.github.io/2017/08/08/definitive-guide-python-imports.html



Going to try and do "absolute imports" with respect to the root directory where main.py exists, then also add sys.path of the root directory to each file so that the user can import individual files for their own testing without erroring or without having to run from the root directory.

### Ex:
Root -> ParentDir -> file1.py + ChildDir -> file2.py

in file1.py to import file2.py:
```
sys.path.append(os.path.dirname(os.path.dirname(os.path.realpath(__file__))))
from ParentDir.ChildDir import file2
file2.whatever()
```


# Variable Name Conventions
## Classes:
Start with capital letters and camelcase. Abstract classes should not have underscores, and classes that inherit from an abstract class should be name stuch that it's AbstractClass_DescriptiveName()

Ex:
```
class BlockEvaluate_Abstract(ABC):
    pass

class BlockEvaluate_TensorFlow(BlockEvaluate):
    pass
```

## Methods:
No capital letters and separated by underscores

Ex:
```
def get_fitness(indiv):
    pass
```

## Variables:
No capital letters and separated by underscores

## File Names:
No capital letters and separated by underscores


# Dataset Language

*Training* -> normal data used to train models

*Validation* -> used to fit hyperparameters; so in our case, used to set fitness if we have models to train (otherwise we only have trianing)

*Testing* -> the dataset external to the whole evolutionary process. Used to test final performance after all evolution done.