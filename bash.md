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

#### Reading a file line by line 
```bash
while IFS='' read -r line || [[ -n "$line" ]]; do
    echo "Text read from file: $line"
done < "$1"
```
https://stackoverflow.com/questions/10929453/read-a-file-line-by-line-assigning-the-value-to-a-variable
