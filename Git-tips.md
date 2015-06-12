# Bash autocompletion and inline status
Add the following to your `~/.bash_profile`:
```
source /Applications/Xcode.app/Contents/Developer/usr/share/git-core/git-completion.bash
source /Applications/Xcode.app/Contents/Developer/usr/share/git-core/git-prompt.sh

DEFAULT="\[\033[0;39m\]" 
CYAN="\[\033[1;36m\]" 
GREEN="\[\033[1;32m\]" 
BLUE="\[\033[1;34m\]" 
YELLOW="\[\033[1;33m\]" 
MAGENTA="\[\033[1;35m\]" 
GRAY="\[\033[0;37m\]" 

PS1="$GREEN(\$(date +%H:%M:%S)) $GREEN\u$GREEN@$GREEN\h$DEFAULT:$CYAN\w$YELLOW\$(__git_ps1 \" (%s)\") $DEFAULT\$ ";
GIT_PS1_SHOWDIRTYSTATE=true
```