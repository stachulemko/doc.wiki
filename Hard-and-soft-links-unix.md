## pros
```
• It is not possible to create hard links for directories. Doing so might transform
the directory tree into a graph with cycles, thus making it impossible to locate a
file according to its name.
• Links can be created only among files included in the same filesystem. This is a
serious limitation, because modern Unix systems may include several filesys-
tems located on different disks and/or partitions, and users may be unaware of
the physical divisions between them.
```
## cons
```
Hard links have two limitations:
• It is not possible to create hard links for directories. Doing so might transform
the directory tree into a graph with cycles, thus making it impossible to locate a
file according to its name.
• Links can be created only among files included in the same filesystem. This is a
serious limitation, because modern Unix systems may include several filesys-
tems located on different disks and/or partitions, and users may be unaware of
the physical divisions between them.
```

## ln - hard link 
```
ln p1.txt p2.txt 

it creating new label new name fo the same data so p2.txt have pointer to p1.txt.
```