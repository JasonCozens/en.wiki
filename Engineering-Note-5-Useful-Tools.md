* http://cr.yp.to/ucspi-tcp.html
* 7zip
* *nix commands
 * <code>ls</code>
  * <code>ls -d */</code>
  * <code>ls -l</code>
 * <code>ps</code>
 * <code>pstree</code>
* *nix string/search commands/programs
 * <code>grep</code>
 * <code>sed</code>
 * <code>awk</code>
## *nix Compound Commands
* List text files ini unix:
 * <code>find . -type f -exec file {} + | grep ASCII</code>

## Linux Daemons
* /etc/init.d

## PowerShell

### Directory Listing

```powershell
Get-ChildItem -Recurse | ?{ $_.PSIsContainer} | Select-Object FullName
```

### Data Structures

Arrays:

```powershell
$ $Directories = D1,D2,D3
```

Given a set of directories containing different numbers of files get the a list of all the file names.

* Dir1
 * f1.txt
 * f2.txt
* Dir2
 * f1.txt
 * f3.txt
* Dir3
 * f2.txt
 * f4.txt

Output:

```powershell
f1.txt
f2.txt
f3.txt
f4.txt
```

```powershell
ls */* | Sort Name -Unique | Select Name
```

### Directory Management

Create a single directroy.

```powershell
$ New-Item DirectoryName -ItemType Directory
```

Create Several Directories:

```powershell
$ New-Item D1,D2,D3,D4 -ItemType Directory
```