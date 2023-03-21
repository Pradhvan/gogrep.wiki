# Welcome to the gogrep wiki!

## Project overview

The project is structed as a typical Go where `main.go` creates a binary in our case `mygrep` that is used for the functionality by the end user. Check [Usage](https://github.com/Pradhvan/gogrep#usage) for more detailed usage guide. 

For the other two directories: 

### cmd

```
.
|-- mygrep.go
|-- mygrep_test.go
`-- testdata
    `-- data.txt

```
* `mygrep.go` has the main logic of the program that searches words, count number of matches and writes to the file if the flag is provided.
* To test all the logic is working correctly `mygrep_test.go` contains all the tests for it. The approach followed for the tests are property based testing with a refrence from [Intro to property based tests](https://quii.gitbook.io/learn-go-with-tests/go-fundamentals/roman-numerals)

### pkg

```
.
|-- ds
|   |-- ds.go
|   `-- ds_test.go
|-- iohandler
|   |-- iohandler.go
|   |-- iohandler_test.go
|   `-- testdata     
`-- parseflag
    |-- parseflag.go
    `-- parseflag_test.go
```

* `pkg` contains all the other packages that are okay use by other packages in our case `cmd` or `main`.


#### ds
* Since `mygrep` reads the file line by line and also matches it with other search word. Sometime with flags like `-B` or `-A` we would require to store that data on the fly. So ds contains a small implementation of a `Queue` to help with store before the match and sotre after the match logic in `mygrep`.

#### iohandler
* It's most some helper functions that written over package `os` like `CheckFileExists`, `IsDirectory` or `ListFilesInDir`. 

#### parseflag

* Since flag parsing is a critical part of the functionality for `mygrep` and it should be fairly tested. So parsing of flag parsing logic got moved out so that it can independtly tested and later on when requirement changes for parsing flags it easily do that.

---

#### Why gogrep and not call is mygrep since the binary that is run is called mygrep ? 
* I wanted to write a similar project in Python called `pygrep` which would later turn into a blog on lessons learned from writing the same project in two different languages. 

#### Why more issues ? 
* Even though the project was born out of a take home assignment it gave a good understanding of Go even though I have just picked up Go. So to learn more added more complex issues to work on in the project.
