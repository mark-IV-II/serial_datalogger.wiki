<!-- markdownlint-disable -->

<a href="https://github.com/mark-IV-II/serial_datalogger/blob/tkinter/serlogger.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Serial Datalogger Module`


---

## <kbd>class</kbd> `logger`
Serial data Logger  class. Variable: log, save_dir. Functions: find_all_ports, capture, save_capture, stop_capture, . 

### <kbd>function</kbd> `__init__`

```python
__init__(log=True, save_dir=None)
```








---

### <kbd>function</kbd> `capture`

```python
capture(
    port_name,
    baud_rate=9600,
    raw_mode=False,
    format_ext='txt',
    timestamp=False,
    decoder='utf-8'
)
```

Capture data coming through serial port of the computer. Arguments include port name, baud rate, raw mode flag, Boolean flag to add timestamp to files, File formats - .txt (default), .csv, .json, Decoder - default utf-8 

---

### <kbd>function</kbd> `find_all_ports`

```python
find_all_ports()
```

Return a list of port names found. OS independent in nature. Unsupported OS raises OSError exception. Support for Linux & MacOS is experimental 

---

### <kbd>function</kbd> `get_default_baud_rates`

```python
get_default_baud_rates() → tuple
```

Return a tuple of predefined baud rates 

---

### <kbd>function</kbd> `get_supported_file_formats`

```python
get_supported_file_formats() → dict
```

Return a dict of supported file types and their extensions 

---

### <kbd>function</kbd> `new_file`

```python
new_file()
```

Create a new file object with new file name 

---

### <kbd>function</kbd> `save_capture`

```python
save_capture(result_file: TextIOWrapper)
```

Save captured data to a desired file. Parameter: result_file - full path to save file 

---

### <kbd>function</kbd> `set_out_path`

```python
set_out_path(new_path: str)
```

Set the output path for saving files. Arguments - new_path 

---

### <kbd>function</kbd> `stop_capture`

```python
stop_capture()
```

Stop execution of serial logger. Sets internal log flag to False 




---

_This part of the documentation was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
