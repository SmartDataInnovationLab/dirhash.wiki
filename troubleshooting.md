Here is a lost of known error-messages and solutions. Note: the messages are shortened, but you should find what you are looking for with "ctrl+f" "<message>"

___

Error: `subprocess.CalledProcessError: Command '['hadoop', 'fs', '-ls', '-R', '/gpfs/smartdata/path/to/folder']' returned non-zero exit status 1`

Additional observation: `hadoop fs -ls -R /gpfs/smartdata/path/to/folder` gives `ls: `/gpfs/smartdata/path/to/folder': No such file or directory`

Problem: hadoop can't find file, because it uses /smartdata/ instead of /gpfs/smartdata/

Solution: use /smartdata/instead of /gpfs/smartdata/

____

Error: `java.lang.ClassNotFoundException: niklasb.sparkhacks.FixedLengthBinaryInputFormat`

Additional observation: `target` folder does not exists inside dirhash folder

Problem: maven project not setup

Solution: install package with `cd dirhash; mvn package`