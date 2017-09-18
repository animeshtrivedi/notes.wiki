#### Reset a hung ssh session 
```bash
~.
```
https://www.cyberciti.biz/faq/openssh-linux-unix-osx-kill-hung-ssh-session/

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
```

#### Reading a file line by line 
```bash
while IFS='' read -r line || [[ -n "$line" ]]; do
    echo "Text read from file: $line"
done < "$1"
```
https://stackoverflow.com/questions/10929453/read-a-file-line-by-line-assigning-the-value-to-a-variable

#### Looping in bash 
```bash 
#!/bin/bash
# Tested using bash version 4.1.5
for ((i=1;i<=100;i++));
do
# your-unix-command-here
echo $i
done
```

#### Directory enum in bash 
you can replace * with some pattern matching 
```bash 
for entry in "$search_dir"/*
do
  echo "$entry"
done
```

#### Who invoked sudo 
https://stackoverflow.com/questions/3522341/identify-user-in-a-bash-script-called-by-sudo
