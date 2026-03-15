### Log Processing with Generators (Slide 8)

Verify you environment

```sh
test -d .git && git branch
```

Commit your previous changes and push them.

Update your branch with the example, which is in a test:

```sh
mkdir tests/count_calls_data
git show 20260317-t-08:tests/count_calls_test.py > tests/count_calls_test.py
git show 20260317-t-08:tests/count_calls_data/api.log > tests/count_calls_data/api.log
git add -f tests/count_calls_data/api.log
git commit -am 'log processing with generators'
git push
```

### asyncio Producer Consumer (Slide 11)

Update your branch with the example, which is in a test:

```sh
git show 20260317-t-11:tests/asyncio_test.py > tests/asyncio_test.py
git commit -am 'asyncio producer-consumer'
git push
```
