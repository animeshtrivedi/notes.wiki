#### Redirect stderr (2) to stdout (1) or vice-versa
```
2>&1 
```

#### See if a variable is empty 
(notice the negation `!`) 
```
if [[ ! $id ]]; 
    echo "$id is empty"
fi