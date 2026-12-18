# Project 4 - File System Test

## Test 1 - Large file support

Run test_bigfile to check whether a large file can be written
and read correctly using double indirect pointers.

Result:
- wrote 16523 sectors
- done; ok

## Test 2 - Block deallocation

Remove the large file using rm big.file and run test_bigfile
again to check whether the freed disk blocks can be reused.

Result:
- wrote 16523 sectors
- done; ok

Both tests passed successfully.