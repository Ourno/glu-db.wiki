# glu-pr2-db help

Application is used to store a list of illegal coast zones.

# Commands

### add
This command is used to call out a coast creation dialog.

Syntax:
```
add
```
Example:
```
> add

Creating coast.
Enter water zone name: Judinka
Enter region name: Odintsovo
Enter location latitude: 35.6518         
Enter location longitude: 37.1651
Enter closed zone length in meters: 15
Enter detection date(dd.mm.yyyy): 25.05.2017
Is data correct? (y/n): y
Successfully created coast.
```

### ls
This command is used to list coasts.

Syntax:
```
ls
```
Example:
```
> ls

Printing 1 coast(s):

1. Water zone: Judinka
Region: Odintsovo
GPS: 35.6518, 37.1651
Closed zone length in meters: 15
Detection date: 25.05.2017
```

### save
Exporting coast data into JSON file.

Syntax:
```
save
```
Example
```
> save

File name (path): test.json
Exported 1 coast(s).
```

### load
Load coast data from JSON file.

Syntax:
```
load
```
Example:
```
> load

File name (path): test.json
Imported 1 coast(s).
```