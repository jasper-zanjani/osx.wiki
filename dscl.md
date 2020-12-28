Directory Service command line utility. Create user ([src](https://sterlingit.com.au/how-to-create-a-user-or-admin-user-in-osx-apple-mac-via-terminal-commands-in-9-simple-steps/), [src](https://blog.travismclarke.com/post/osx-cli-user-management/))
```sh
sudo dscl . -create /Users/$USERNAME
# Setting default shell
sudo dscl . -create /Users/$USERNAME UserShell "/usr/local/bin/bash"
# Setting full name
sudo dscl . -create /Users/$USERNAME RealName "John Doe"
# Setting user ID
sudo dscl . -create /Users/$USERNAME UniqueID $USERID
# Setting group ID
sudo dscl . -create /Users/$USERNAME PrimaryGroupID $USERID
# Setting user home directory
sudo dscl . -create /Users/$USERNAME NFSHomeDirectory $HOMEDIR
```
List all properties for a user
```sh
dscl . -read /Users/$USERNAME
```