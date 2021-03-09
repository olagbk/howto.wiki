### Encrypt a message with PGP
`echo "string to encode" | gpg --encrypt --armor --recipient <public key> --no-version`
### Clear bash history
`rm ~/.bash_history`
### Delete all branches except master
`git branch | grep -v "master" | xargs git branch -D`