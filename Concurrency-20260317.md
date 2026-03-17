### Log Processing with Generators (Slide 9)

Verify you environment

```sh
test -d .git && git branch
```

Commit your previous changes and push them.

Update your branch with the example, which is in a test:

```sh
mkdir tests/count_calls_data
git show 20260317-t-09:tests/count_calls_test.py > tests/count_calls_test.py
git show 20260317-t-09:tests/count_calls_data/api.log > tests/count_calls_data/api.log
git add -f tests/count_calls_data/api.log
git commit -am 'log processing with generators'
git push
```

### asyncio Producer Consumer (Slide 12)

Update your branch with the example, which is in a test:

```sh
git show 20260317-t-11:tests/asyncio_test.py > tests/asyncio_test.py
git commit -am 'asyncio producer-consumer'
git push
```

### Show Acquire Status (Slide 15)

Update your hello with this template:

```sh
git show 20260317-t-15:slicops/sliclet/hello.py > slicops/sliclet/hello.py
git commit -am 'display acquire status'
git push
```

### Mock IOC for Tests (Slide 19)

Update your hello test with this template:

```sh
git show 20260317-t-19:tests/sliclet/hello_test.py > tests/sliclet/hello_test.py
git commit -am 'mock ioc template'
git push
```

### threading Producer Consumer (Slide 22)

Update your hello with this template:

```sh
git show 20260317-t-22:tests/threading_test.py > tests/threading_test.py
git commit -am threading producer-consumer'
git push
```
