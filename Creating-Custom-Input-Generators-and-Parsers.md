# Creating Custom Input Generator and Parsers

If you need a new input generator or a new result parser, create a new app named `scanner_YOURSCANNER`.

In this app, define the new input generator and/or parser in a file named `scanners.py`, it will be auto-discovered and imported by this app.

## Input Generator

To define an input generator simply write a generator function and register it as scanner input:

```python
from scanners.parsers._input_registry import register
@register('TYPE_OF_RECORD', 'Hostnames with some criteria')
def list_my_stuff():
    """
    :return: iterator with all Hosts/DNS Records that obey this criteria
    """
    for something in SomeModel.objects.filter(field=criteria):
        yield something.hostname
```

## Parser

To define a parser create the following class, also in `scanners.py` inside your `scanner_MYSCANNER` app:

```python
from scanners.parsers._parser_registry import register as parser_register
from scanners.parsers.base import BaseParser
@parser_register('CHOOSE_A_KEY_NAME_FOR_PARSER', 'My Scanner Parser')
class MyScanner(BaseParser):
    def parse(self, rootbox, scanner, timestamp, filepath):
        # filepath will point to a temporary directory holding copies from scanner /output/ files
        # do whatever you please with them
```

# Testing

* Uncomment/run `dockerd` from the `dev/docker-compose.yaml` stack
* Run `dev/add_test_rootbox_and_scanner.py` (or add rootbox/scanner manually)
* Run `manage.py run_scanner YOUR_SCANNER_NAME` and this should start the scanner in your test dockerd
* Run `manage.py resync_rootbox -r YOUR_ROOTBOX` (if it wasn't running already) and it will retrieve the files and process them (check `ScannerResult` if your scanner does not have a specific `parser`, otherwise check your result tables for them)