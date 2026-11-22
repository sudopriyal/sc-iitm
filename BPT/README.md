# Guide for using nano text-editor

Initialize any prerequisites if mentioned in the question before solving the question.

```
synchro init
```

1. Create and open `script.sh` in Nano

```
nano script.sh
```

This creates and opens `script.sh` in nano text-editor

2. Paste the provided solution as is in script.sh

3. Save and Exit

- Press `Ctrl + O` to Save the file
- Press `Enter` to confirm the filename
- Press `Ctrl + X` to exit Nano

4. Submit the Solution

```
synchro eval
```

## If `synchro eval` fails / Solution is not accepted by the VM

Run:

```
chmod +x script.sh
```
Run evaluation again:

```
synchro eval
```