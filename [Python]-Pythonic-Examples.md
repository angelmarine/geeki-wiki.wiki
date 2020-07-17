```python

import os.path

data_folder = os.path.join("source_data", "text_files")
file_to_open = os.path.join(data_folder, "raw_data.txt")

f = open(file_to_open)
print(f.read())


from pathlib import Path

data_folder = Path("source_data/text_files/")
file_to_open = data_folder / "raw_data.txt"

f = open(file_to_open)
print(f.read())


if (n := len(a)) > 10:
    print(f"List is too long ({n} elements, expected <= 10)")

x = 3
print(f'{x*9 + 15=}')

# x*9 + 15=42


```



```python
even = []

for i in range(100):
    if i%2 == 0:
        even.append(i)

even = [i for i in range(100) if i%2 == 0]
```

```python
a = 1
b = 2
temp = a
a = b
b = temp

a, b = b, a
```

```python
while 1:
    # some code

while True:
    # some code
```

```python

#check whether int conversion will raise an error
if not isinstance(s, str) or not s.isdigit:
    return None
elif len(s) > 10:    #too many digits for int conversion
    return None
else:
    return int(str)

try:
    return int(str)
except (TypeError, ValueError, OverflowError): #int conversion failed
    return None

```

```python
abbr = ["lib", "ug5", "ct1", "ct5", "ct7"]
full = ["Library", "UG Hall 5", "LG1 Canteen", "McDonalds", "LG7 Canteens"]

pairs = {abbr[i]: full[i] for i in range(len(abbr))}

abbr = ["lib", "ug5", "ct1", "ct5", "ct7"]
full = ["Library", "UG Hall 5", "LG1 Canteen", "McDonalds", "LG7 Canteens"]

pairs = dict(zip(abbr,full))
    
for line in open("hello.txt"):
    print(line)


with open("hello.txt") as hello_file:
    for line in hello_file:
        print(line)


four_nones = [None] * 4

letters = ['s', 'p', 'a', 'm']
word = ''.join(letters)

letters = ['s', 'p', 'a', 'm']
word = ''
for letter in letters:
    word += letter


s = set(['s', 'p', 'a', 'm'])

def lookup_set(s):
    return 's' in s

l = ['s', 'p', 'a', 'm']

def lookup_list(l):
    return 's' in l


if name:
    x = 2
else:
    x = 1

x = 1 if (name is None) else 2

```

