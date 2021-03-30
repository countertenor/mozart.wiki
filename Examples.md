```
import os
import subprocess

print('{{.values.value1}} {{.values.value2}}')

print(3/2)

{{.my_func}}

my_func('hello')

{{- writeContentToFile .py1 "py1.py"}}

subprocess.call(['python', 'py1.py'])

if os.path.exists("py1.py"):
  os.remove("py1.py")
```

```
DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" &> /dev/null && pwd -P )"
echo "$DIR"
{{writeContentToFile .a "abc.sh"}}
./abc.sh
rm abc.sh
```